# Ontwerp: treinen koppelen en splitsen op een station (JGRPP)

Status: **concept v3, alle vragen beantwoord**. Er is nog geen code geschreven.
Branch: `feature/train-coupling`

## 1. Doel

Een trein die uit meerdere treinstellen bestaat, kan op een station gesplitst worden. Twee of meer treinen kunnen op een station tot één trein samengevoegd worden.

- Een trein die komt aankoppelen, mag met beperkte snelheid langs het sein voor het bezette perron. Hij rijdt tot achter de wachtende trein en koppelt daar. Er mag **nooit** een botsing ontstaan.
- Elk treinstel houdt zijn eigen orderlijst en dienstregeling. Na het splitsen gaat elk stel vanaf dat station verder met zijn eigen dienstregeling.

### Besluiten van de opdrachtgever

| Onderwerp | Besluit |
|---|---|
| Dienstregeling tijdens het gekoppelde traject | Beide dienstregelingen lopen door. Het passieve stel toont de orders die het met de leider deelt **grijs en alleen-lezen**. |
| Herkomst van die grijze orders | Ze worden **automatisch gespiegeld** van de leidende trein. |
| Welke trein leidt | Dit wordt **in de order** ingesteld. |
| Met wie wordt gekoppeld | Met een trein uit een opgegeven **groep of orderlijst** die op dat station een koppelorder heeft. Treinen uit dezelfde groep of orderlijst mogen ook met elkaar koppelen. |
| De partner is (te) laat | Wachten zolang de dienstregeling toestaat, daarna alleen verder. |
| Wat elk stel doet na het splitsen | Elk stel volgt zijn **eigen orderlijst**. Gebruiken twee stellen dezelfde lijst, dan bepaalt een conditionele order wie wat doet. |
| Te ondersteunen seinen | **Padseinen (PBS)** en **realistisch remmen**. Blokseinen vallen buiten de scope. |
| Seinbeeld | Het **rangeerbeeld** als het sein dat heeft. Anders **groen knipperend**. Lukt dat niet, dan **groen en geel tegelijk**. |
| Reizigers | Reizigers komen, voor zover mogelijk, terecht in het treinstel dat naar hun bestemming gaat. Op het gedeelde traject wisselen ze zo nodig van stel. |
| Depot | Service "in en uit" mag zonder melding. Echt stoppen in het depot mag, maar wordt **afgeraden** met een melding. Een vlag op de depotorder schakelt die melding uit. In het depot mag je alleen **ombouwen (refit) en starten of stoppen**. |
| Seinbeeld bij een NewGRF-sein zonder ondersteuning | **Geel** ("Prepare to stop"). |
| Aantal treinen per combinatie | **Hoogstens twee.** Een trein die al gekoppeld rijdt, kan geen tweede `Koppelen`-order krijgen. Elke trein mag zelf uit meerdere fysieke stellen bestaan, bijvoorbeeld 2-2 + 3 = 2-2-3 (§5.3). |
| Koppelsnelheid | **40 km/u** vanaf het sein en **15 km/u** op de laatste tegel. |

## 2. Begrippen

- **Treinstel / trein (unit):** een oorspronkelijke, zelfstandige trein (dienst) met een eigen voorste voertuig, orders en dienstregeling. Zo'n trein kan zelf uit meerdere fysieke stellen bestaan; die worden niet apart behandeld.
- **Combinatie:** twee gekoppelde treinen die als één `Train`-keten rijden.
- **Leider:** het stel waarvan het voorste voertuig het voorste voertuig van de combinatie is. Zijn orders bepalen de route.
- **Passief stel:** een stel in de combinatie dat niet leidt. Zijn eigen gegevens staan in een **koppelrecord** (§5).

## 3. Orders

### 3.1 Nieuwe vlaggen op de stationsorder

Een nieuw ordertype is niet handig, want er is nog maar één waarde vrij (`OT_END` = 15, type van 4 bits). Daarom komt alles als vlaggen op `OT_GOTO_STATION`. Bij stationsorders zijn bits 8–15 van `Order::flags` nog vrij.

| Bits | Betekenis |
|---|---|
| 8–9 | Koppelmodus: `Geen` / `Koppelen` / `Splitsen` |
| 10 | Leider bij koppelen: `Wachtende trein leidt` / `Aankomende trein leidt` |
| 11–12 | Positie na splitsen (alleen bij `Splitsen`): `Eigen deel` / `Voorste deel` / `Achterste deel` (§4.4a) |
| 13–15 | Gereserveerd |

Het **partnerfilter** (alleen bij `Koppelen`) staat in `OrderExtraInfo`:

- `xdata2` bits 0–1 geven het filtertype: `Elke` / `Groep` / `Orderlijst`.
- `xdata` bevat het `GroupID` of het `OrderListID`.

Een orderlijst kies je in de GUI door op een trein met die lijst te klikken, zoals bij "orders delen". Verdwijnt de groep of lijst, dan valt het filter terug op `Elke` en geeft `CheckOrders` een waarschuwing.

### 3.2 `Koppelen` werkt symmetrisch

Eén vlag dekt beide rollen, dus het werkt ook als beide stellen dezelfde orderlijst hebben.

- **Er staat nog geen geschikte partner:** de trein rijdt het perron op en **wacht op koppeling**.
  - Hij wacht maximaal de wachttijd uit de dienstregeling.
  - Is er geen wachttijd ingesteld, dan wacht hij één laad- en loscyclus.
  - Daarna vertrekt hij alleen (§3.5).
- **Er staat al een geschikte partner te wachten:** de trein rijdt het bezette perron op (§6) en koppelt.

Twee treinen passen bij elkaar als aan alle drie de voorwaarden is voldaan:

- **beide** hebben voor dit station een `Koppelen`-order als huidige order;
- elk valt binnen het filter van de ander;
- de partner staat stil in het perron, met `OT_LOADING` of `OT_WAITING` voor deze order.

Een **combinatie** is nooit een geschikte partner, en een combinatie koppelt zelf ook niet (§5.3).

**Wie leidt:** de leidervlag in de order van de **aankomende** trein beslist. Wijkt de wachtende trein daarvan af, dan geeft `CheckOrders` een waarschuwing.

### 3.3 `Splitsen`

- De combinatie stopt op een station.
- Heeft een passief stel daar een `Splitsen`-order als huidige order, dan wordt dat stel afgesplitst.
- Heeft de leider daar een `Splitsen`-order, dan worden **alle** stellen losgemaakt. Dat is nodig voor één gedeelde orderlijst.
- Het splitsen gebeurt **bij aankomst, vóór het laden en lossen**. Daarna laadt en lost elk stel volgens zijn eigen order, en gaat verder met de volgende order uit zijn eigen lijst. Dit is ook de basis voor de juiste verdeling van reizigers (§7).
- Voor het splitsen van een stel dat in het midden van de combinatie staat, zie §5.3.
- Welk fysiek deel na het splitsen welke dienst rijdt, kan per `Splitsen`-order worden ingesteld (§4.4a).

### 3.4 Gespiegelde orders bij het passieve stel

- In de **opgeslagen** orderlijst van het passieve stel staan alleen zijn eigen orders, bijvoorbeeld `… B (Koppelen) → E (Splitsen) → …`.
- Zolang het stel gekoppeld is, toont het orderscherm daartussen de orders van de leider. Het gaat om de orders vanaf het koppelpunt tot het station van de `Splitsen`-order. Ze zijn **grijs en alleen-lezen**, met de tijden van de leider.
- Stopt de combinatie op een station dat de huidige order van het passieve stel is, maar zonder `Splitsen`, dan gaat ook de order van het passieve stel een stap verder. Zo werkt het ook als beide lijsten alle stops bevatten, zoals bij één gedeelde lijst.
- In het dienstregelingsscherm is `B → E` één rit, met de gespiegelde stops grijs eronder. De vertraging van het passieve stel wordt normaal berekend bij aankomst op E.

### 3.4a Dienstregeling van het passieve stel (fase 4)

Het passieve stel houdt zijn eigen order- en dienstregelingsgegevens bij, precies alsof het zelf rijdt. Zo klopt zijn vertraging na het splitsen, en kan het vertrekbord er gewoon mee rekenen.

- **Tick:** bij elke tick verhoogt de leider ook `current_order_time` van het passieve stel.
- **Naar de volgende stationsorder:** bij het koppelen en bij elk vertrek loopt het passieve stel door zijn orders tot de volgende stationsorder, zoals `ProcessOrders` dat doet:
  - conditionele orders, slots en tellers worden uitgevoerd;
  - depot-, waypoint- en labelorders worden overgeslagen, met een normale dienstregelingsstap;
  - stationsorders met "niet stoppen op bestemming" (via) ook. Ze bepalen alleen de route, en die volgt de leider. Zonder deze regel bleef het passieve stel op zo'n order staan als de leider er doorheen reed. Bij RB33 is dat "Aachen Rangeerterrein" vóór het depot; het stel liep daarna één order achter en reed na het splitsen terug naar het rangeerterrein;
  - de huidige order (`current_order`) wordt die stationsorder.
- **Weer in de pas** (`ResyncCoupledPassiveOrders`): stopt de combinatie op een station dat niet bij de huidige order van het passieve stel hoort, dan zoekt het stel vooruit naar zijn eerste stationsorder bij dit station waar het stopt, en gaat daarmee verder (zoals "ga naar order"). Dat gebeurt als de leider een station van het passieve stel passeert zonder te stoppen. Het zoeken stopt bij een koppel- of splitsorder, zodat het stel nooit het deel van zijn orders na het splitsen overslaat. Staat de huidige order zelf op koppelen of splitsen, dan wordt niet gezocht. Vindt het stel niets, dan blijft de order staan.
- **Stop op het station van de huidige order, zonder splitsen:**
  - Bij aankomst wordt de reistijd verwerkt (`UpdateVehicleTimetable(passief, true)`) en wordt de huidige order "laden".
  - Bij vertrek van de leider wordt de wachttijd verwerkt (`UpdateVehicleTimetable(passief, false)`), en gaat het stel door naar de volgende order.
  - Er wordt niet echt geladen. Het passieve stel komt niet in de laadlijst van het station; laden per stel volgt in §7.
- **Splitsen:** het afgesplitste stel komt normaal aan via `BeginLoading`. De reistijd sinds het vorige station is dan goed, omdat de tick doorliep.
- **Koppelstation:** laden beide treinen daar, dan blijft het passieve stel na het koppelen in "laden" staan en vertrekt het met de combinatie (§7.2b). Anders gaat het bij het koppelen meteen door naar zijn volgende stationsorder.
- **Vertrek:** de leider bepaalt wanneer de combinatie vertrekt. Vertrekt hij eerder of later dan de dienstregeling van het passieve stel zegt, dan telt dat als vroeg of te laat voor het passieve stel.
- **Scheduled dispatch** werkt zonder extra code, omdat `UpdateVehicleTimetable` het slot opeist bij aankomst op een dispatch-order.
- **Vertrekborden:** het passieve stel telt mee met zijn eigen orders, dienstregeling en vertraging, alsof het niet gekoppeld is. Ook als het passieve stel het eerste voertuig van zijn gedeelde orderlijst is, wordt die lijst meegenomen.

**Controle bij het koppelen:** het station van de volgende `Splitsen`-order of stationsorder van het passieve stel moet voorkomen in de komende orders van de leider (één ronde vooruit). Zo niet, dan wordt er niet gekoppeld, want het stel zou nooit meer loskomen. De speler krijgt dan een nieuwsbericht.

### 3.5 Nieuwe conditionele variabele

`OrderConditionVariable::CouplingRole` krijgt waarde 23. Daar is ruimte voor, want het veld heeft 5 bits. Mogelijke vragen aan deze variabele:

- is dit stel gekoppeld;
- leidt dit stel;
- was dit stel bij de laatste splitsing het afgesplitste deel;
- is het laatste koppelen mislukt (wachttijd verstreken).

Voorbeeld met één gedeelde orderlijst (A→B met twee stellen, B→C met één):

```
1  A  laden
2  B  Splitsen
3  Ga naar 6 als "was afgesplitst deel"
4  C  laden
5  B  Koppelen (orderlijst: deze, aankomende leidt)  → daarna naar 7
6  B  Koppelen (orderlijst: deze)                    [afgesplitst deel wacht hier]
7  A
```

*Gebouwd:* de conditiewaarde kiest de rol: 0 = gekoppeld, 1 = leidt de combinatie, 2 = afgesplitst bij de laatste splitsing (vlag `SplitOffLast`), 3 = laatste koppeling mislukt. Die laatste vlag (`CouplingFailedLast`) wordt gezet als een trein een `Koppelen`-order verlaat zonder gekoppeld te zijn, en gewist als hij gekoppeld vertrekt. Alleen "is waar" en "is onwaar" zijn toegestaan.

### 3.6 Depotorder (zie ook §8)

Er komt een nieuwe vlag in `OrderDepotExtraFlags`: **"Gekoppelde combinatie toegestaan"**.

### 3.7 JSON-export van orders

*Gebouwd:* stationsorders krijgen de velden `coupling-mode` (`none`/`couple`/`split`), `coupling-arriving-leads`, `coupling-filter` (`any`/`group`/`order-list`), `coupling-filter-id` en `coupling-split-position` (`front`/`rear`, alleen bij `split`; ontbreekt bij `Eigen deel`). Depotorders krijgen `depot-coupled-allowed`. Bij het importeren worden de koppelmodi pas na alle orders gezet: eerst alle `Splitsen`, dan alle `Koppelen`. Zo is de volgorde steeds geldig.

### 3.8 Koppelslot: alleen koppelen bij gemarkeerde vertrekken (fase 6)

**Doel:** op een lijn met Scheduled Dispatch alleen bij bepaalde vertrekken koppelen. Voorbeeld RS3: een korte rit Leeuwarden–Sneek wacht in Sneek op de trein uit Stavoren, en om 08:32 rijden ze samen naar Leeuwarden. Bij de andere vertrekken uit Sneek wordt niet gekoppeld, ook niet als er toevallig twee treinen tegelijk staan.

**Besluiten van de opdrachtgever:**

| Onderwerp | Besluit |
|---|---|
| Markering | Een eigen slotvlag **"Koppelen"** in Scheduled Dispatch, naast "Slot hergebruiken" en de tags. |
| Order | Een gewone `Koppelen`-order met het nieuwe partnerfilter **"Zelfde vertrekslot"**. Leider en positie stel je in zoals altijd. |
| Orderlijsten | Voorlopig moeten beide treinen **één gedeelde orderlijst** hebben. De code legt al wel voorwerk voor aparte lijsten. |
| Vertrekbord | Een gekoppeld vertrek staat als **één regel** op het bord (§9.1). |

**Slotvlag:** `DispatchSlot::SDSF_COUPLE` gebruikt bit 1 van `DispatchSlot::flags`. Die bit was nog vrij en de vlaggen worden al opgeslagen, dus het savegame-formaat verandert niet. In het slotmenu staat de schakelaar "Koppelen bij dit vertrek". De tooltip en de slotlijst tonen de vlag ook. JSON: veld `coupling` in het slot.

**Twee treinen per slot:** een koppelslot mag door een tweede trein worden opgeëist, net als bij "Slot hergebruiken". Dat geldt in `GetScheduledDispatchTime` en in de voorspelling van het vertrekbord. Een derde trein die binnen de maximale vertraging aankomt, kan het slot ook nog krijgen. Hij koppelt dan niet, want een combinatie is nooit partner (§5.3), en vertrekt alleen. Dat geval is bewust niet afgevangen.

**Partnerfilter "Zelfde vertrekslot":** `OrderCouplingFilter::DispatchSlot` (waarde 3) in `xdata2` bits 0–1. Het filter werkt alleen op een stationsorder met een dispatch-schema; anders waarschuwt `CheckOrders`.

- **Actief of niet:** `GetCurrentCouplingOrder` geeft de order alleen terug als het vertrekslot van de trein de vlag `Koppelen` heeft. Zonder vlag gedraagt de order zich als een gewone stop. Alles wat via die functie loopt, volgt daardoor vanzelf: aanrijden en koppelen, het seinbeeld, "Wacht op koppeling" in de statusbalk en de vlag "laatste koppeling mislukt" (§3.5).
- **Vertrekslot van een trein** (`GetCouplingDispatchSlot`):
  - *Staat de trein bij deze order te laden of te wachten:* dan is het slot dat hij bij aankomst heeft opgeëist bepalend, uit `dispatch_records`. Een record van een eerder bezoek telt niet mee. Het slot moet minstens `aankomst − max. vertraging` zijn, met `aankomst = nu − current_order_time`.
  - *Rijdt de trein er nog heen:* dan wordt het slot voorspeld met `GetScheduledDispatchTime(schema, nu + resterende reistijd + wachttijd)`. De resterende reistijd is de dienstregelingsreistijd min `current_order_time`, minimaal 0.
- **Partners:** twee treinen passen bij elkaar als beide de vlag hebben en `CouplingDispatchSlot::IsSameDeparture` waar is: zelfde station en zelfde vertrektijd. Voorlopig horen daar ook dezelfde orderlijst en hetzelfde schema bij. Voor aparte lijsten hoeft later alleen die laatste eis te vervallen.
- **"Kan het vertrek halen":** een trein die te laat is voor het koppelslot, krijgt een later slot en koppelt dus niet. De wachtende trein vertrekt op zijn slot alleen (§3.2). Er wordt niet langer gewacht.
- **Na het koppelen:** beide treinen hebben hetzelfde slot opgeëist, dus de combinatie vertrekt op dat slot.

**Volgorde en splitsen:** het filter verandert de koppelmodus niet. De volgordecontrole (§3.1) en de `Splitsen`-order werken dus ongewijzigd. Een `Splitsen`-order doet niets bij een trein die niet gekoppeld rijdt.

**Testopzet RS3** ("Friese Coupler", trein 30 plus vier klonen, gedeelde orderlijst):

- **Dienstregeling Sneek > Leeuwarden:** alle vertrekken op :02 en :32 zijn :05 en :35 geworden, met 4 minuten maximale vertraging. Extra vertrek: 20:35.
- **Koppelslots in Sneek** (order 23): 08:35, 19:35 en 0:05. De korte ritten vertrekken uit Leeuwarden om 07:53, 18:53 en 23:23. De treinen uit Stavoren vertrekken daar om 08:00, 19:00 en 23:30.
- **15:53 Leeuwarden met twee treinstellen:**
  - de 15:32 uit Sneek vertrekt om 15:28 en heeft tag 3. Een conditionele order ("slot heeft tag 3") vóór de Leeuwarden-order stuurt hem naar order 3 in plaats van naar het depot;
  - koppelslot op order 3 (Leeuwarden, schema "Leeuwarden"). Die order stopt aan het begin van het perron, want het perron is maar twee tegels lang;
  - `Splitsen` op order 11 (Sneek, heenreis), positie "voorste deel";
  - het voorste stel (de leider) rijdt door naar Stavoren;
  - het achterste stel gaat via conditionele orders ("leidt" / "gekoppeld") naar order 23 en keert als de 16:35 naar Leeuwarden.
- **Infrastructuur:** dubbelspoor Wiuwert–Boazum en IJlst–Oudega. Zonder dat dubbelspoor doen de treinen uit Stavoren 36–39 minuten over Stavoren–Sneek en missen ze hun slot.
- **Uitslag:** een dag gesimuleerd. Alle koppelingen en splitsingen gebeuren volgens de dienstregeling, zonder botsingen.

**Bekende beperking:** reserveert de aankomende trein zijn pad naar het station voordat de partner in het perron staat, dan kan dat pad niet meer naar het perron van de partner worden omgeleid. De partner moet er dus eerder staan dan de aankomende trein zijn laatste reservering maakt. Bij Leeuwarden 15:53 was dat de reden om de rit uit Sneek op 15:28 te zetten in plaats van 15:25.

## 4. Fysiek koppelen en splitsen

### 4.1 Volgorde in de keten en rijrichting

Geïmplementeerd in fase 1 (`train_coupling.cpp`):

- **Welke treinen passen aan elkaar:** de keten van de combinatie bestaat uit een eerste deel en een tweede deel. Twee treinen kunnen koppelen als het laatste voertuig van de ene trein en het eerste voertuig van de andere precies zo staan als twee opeenvolgende voertuigen in één keten. Dat betekent: dezelfde richting, op één lijn, en de afstand tussen hun middelpunten zoals `Train::CalcNextVehicleOffset` die verwacht.
- **Zelfde richting** (de aankomende trein rijdt tegen de achterkant van de wachtende): de keten wordt `wachtende + aankomende`. Er hoeft geen voertuig om.
- **Kop tegen kop of staart tegen staart:** dit wordt in fase 1 nog geweigerd. In fase 2 wordt de aankomende trein in dat geval eerst omgedraaid. Dat mag, want hij staat dan stil.
- Een combinatie krijgt de rijrichting (`DrivingBackwards`) van het eerste deel.

### 4.2 Identiteit van de treinen

- **Waar de identiteit staat:** onder "identiteit" valt alles wat bij de dienst hoort: orders, orderindexen, dienstregeling, unitnummer, naam, groep, winst, slots en de laadstatus. De identiteit van het passieve stel **blijft op zijn eigen kopvoertuig staan**. Dat voertuig verliest alleen de status "voorste voertuig" (`GVSF_FRONT`) en krijgt de vlag `CoupledPassiveHead`.
  - Voordeel: het blijft gewoon lid van zijn gedeelde orderlijst. Wordt de orderlijst bewerkt terwijl de trein gekoppeld rijdt, dan worden zijn orderindexen automatisch bijgewerkt.
- **Leider fysiek achteraan:** het voorste voertuig van de keten draagt altijd de identiteit van de leider. Zit de leider fysiek in het tweede deel, dan worden de identiteiten van de twee kopvoertuigen verwisseld (`SwapTrainIdentities`). Bij het splitsen worden ze teruggewisseld. Fysieke eigenschappen blijven bij het voertuig, zoals `DrivingBackwards`, prototype en laadstation per wagon.
- **NewGRF-koppelcallback:** de callback `CBID_TRAIN_ALLOW_WAGON_ATTACH` wordt bij koppelen bewust **niet** gecontroleerd. Die callback is bedoeld voor het samenstellen van treinen in het depot. Hij zou ook het koppelen van twee verschillende treinstellen weigeren, terwijl dat in de werkelijkheid gewoon kan. Alleen de maximale treinlengte wordt gecontroleerd.

### 4.3 `CoupleTrains(waiting, arriving, arriving_leads)`

1. Geef de padreserveringen van beide treinen vrij.
2. Het passieve stel verlaat het station: `LeaveStation`, gaat naar de volgende order, en de huidige order wordt leeggemaakt.
3. Het laadstation wordt per wagon vastgelegd (`LastLoadStationSeparate`).
4. Het passieve stel telt niet meer mee in de groepsstatistiek. Zijn groep wordt bewaard in het record.
5. Zo nodig worden de identiteiten verwisseld. Daarna worden de ketens gekoppeld: `SetNext` en `NormaliseSubtypes`.
6. Daarna volgen `UpdateTrainGroupID`, `ConsistChanged(CCF_TRACK)`, `CheckBreakdownFlags`, `InvalidateVehicleTickCaches` en `ReserveTrackUnderConsist`.

### 4.4 `SplitCombination(head)`

1. De keten wordt geknipt vóór de passieve kop. Die krijgt weer `GVSF_FRONT`.
2. Zijn groep wordt hersteld. Waren de identiteiten verwisseld, dan worden ze teruggewisseld.
3. Daarna: groepsstatistiek, `ConsistChanged`, en de reserveringen voor beide treinen.
4. De passieve trein krijgt een lege huidige order. Hoe hij daarna verdergaat (de `Splitsen`-order, laden), komt in fase 3.

### 4.4a Positie na splitsen

**Probleem:** standaard rijdt elk fysiek deel na het splitsen zijn eigen dienst verder. In een T-opstelling kan het deel dat moet keren dan vóór het deel staan dat rechtdoor moet. Geen van beide kan dan vertrekken.

**Oplossing:** bij het splitsen worden zo nodig de diensten van de twee delen verwisseld, met `SwapTrainIdentities`. De fysieke treinstellen blijven staan waar ze staan; alleen de dienst wisselt van treinstel. Dat gebeurt in het echt ook.

- **Instelling per `Splitsen`-order** (bits 11–12, alleen zichtbaar bij `Splitsen`): "Na splitsen verder als":
  - `Eigen deel` (standaard): het deel waarmee de dienst heeft gekoppeld;
  - `Voorste deel`: het deel dat voorop staat in de rijrichting bij aankomst op het splitsstation;
  - `Achterste deel`: het andere deel.
- **Welke order telt:** de `Splitsen`-order van de leider of van het passieve stel op dat station. Een stop zonder `Splitsen` telt niet mee. Hebben beide stellen een instelling die elkaar tegenspreekt (allebei voorop of allebei achterop), dan wint de **leider**. Staat alleen bij één stel een positie, dan krijgt het andere stel het overige deel.
- **Splitsen:** `SplitCombination` wisselt de identiteiten als de leider na het splitsen op het tweede deel van de keten moet staan. Zonder instelling is dat precies als de identiteiten bij het koppelen waren verwisseld; dat is het oude gedrag. Het wisselen gebeurt vóór het vertrek of het verder laden van het afgesplitste stel. Daardoor horen `SplitOffLast`, de laadstatus en de vensters meteen bij de juiste dienst.
- **Lading (§7.2b):** `GetCouplingSplitRoute` geeft het vervolgstation per **fysiek deel**. Bij een wissel worden die van de leider en het passieve stel dus omgedraaid. Zo laden de wagons onderweg al de reizigers voor de dienst die dat deel na het splitsen rijdt, en verhuist `ExchangeCargoBeforeSplit` de rest naar het goede deel.
  - Voor de rijrichting telt de huidige rijrichting. Keert de combinatie tussen koppelen en splitsen, dan klopt de keuze bij het instappen niet. Op het splitsstation wordt het dan alsnog rechtgezet door het overstappen in de trein.
- **Gevolgen:**
  - De diensten wisselen van materieel, dus ook van capaciteit en eventueel van type. De motortellingen per groep volgen het materieel (`UpdateTrainGroupID`).
  - Lading die op het splitsstation wordt gelost, wordt geboekt op de dienst die het deel na het splitsen rijdt.
- **Handmatig splitsen** (het consolecommando `split_train`) gebruikt altijd `Eigen deel`.

## 5. Datamodel

### 5.1 Koppelrecord

Een eenvoudige tabel `_train_couplings`, met als sleutel het kopvoertuig van de combinatie. Er is geen aparte pool, omdat de identiteit van het passieve stel op het voertuig zelf blijft staan.

```cpp
struct TrainCoupling {
	VehicleID head;             ///< Kop van de combinatie, draagt de identiteit van de leider
	VehicleID passive_head;     ///< Kop van het tweede deel, draagt de identiteit van het passieve stel
	GroupID passive_group;      ///< Groep van het passieve stel
	bool identities_swapped;    ///< Identiteiten van de twee koppen zijn verwisseld bij het koppelen
};
```

- **Savegame:** chunk `TCPL`, feature `XSLFI_TRAIN_COUPLING`. De vlaggen `CoupledCombination` en `CoupledPassiveHead` gaan mee in de bestaande 32-bit treinvlaggen. Na het laden controleert `ValidateTrainCouplings` de consistentie.

### 5.2 Koppeling met de rest van het spel

- **Gedeelde orderlijst:** het passieve kopvoertuig blijft in `next_shared`, ook al is het geen voorste voertuig meer. Code die over gedeelde voertuigen loopt, moet hiermee overweg kunnen. Het gaat om afstand houden tussen treinen, vertrekborden, de lijst met gedeelde voertuigen en scheduled dispatch. Dat wordt nagelopen in fase 4, en blijft **het grootste risico** (§10).
- **Slots en tellers:** een stel blijft lid van zijn slots, op basis van het `VehicleID` van zijn identiteit. Bij een identiteitswissel worden de slots meegewisseld (`TraceRestrictSwapVehicleOccupantInAllSlots`).
- **Tick:** de leider verhoogt bij elke tick ook `current_order_time` van het passieve stel (§3.4a).
- **Op `Train`:**
  - vlag `VehicleRailFlag::CoupledCombination` (kop van de combinatie);
  - vlag `VehicleRailFlag::CoupledPassiveHead` (kop van het passieve stel);
  - in fase 2: `coupling_target` (`VehicleID`) en vlag `CouplingApproach`.

### 5.3 Hoogstens twee treinen per combinatie

**Besluit:** een combinatie bestaat voorlopig uit hoogstens **twee treinen**: één leider en één passieve trein.

- **Trein = dienst.** Een "trein" in dit ontwerp is een `Train` met een eigen orderlijst. Hoe die fysiek is opgebouwd, maakt niet uit.
  - Voorbeeld: dienst 1 bestaat uit twee stellen van twee wagons, die in het depot als één trein zijn samengesteld. Dienst 2 is één stel van drie wagons. Samen vormen ze **2-2-3**.
  - Bij het splitsen komen precies **2-2** en **3** terug.
  - Grenzen tussen fysieke stellen binnen één dienst worden niet bijgehouden en nooit gesplitst.
- **Een trein die al gekoppeld is, kan niet nog een keer koppelen.** Dat wordt op twee niveaus afgedwongen. De orderlijst blijft altijd vrij aan te passen, ook terwijl een trein gekoppeld rijdt.
  1. **Statische controle (`PreInsertOrderCheck` / `CmdModifyOrder` / `CheckOrders`):** tussen een `Koppelen`-order en de eerstvolgende `Splitsen`-order in dezelfde lijst mag geen tweede `Koppelen`-order staan. Zo'n order wordt geweigerd bij het invoegen of wijzigen, met de foutmelding "Eerst een Splitsen-order nodig voor een volgende Koppelen-order". Een bestaande lijst met dit probleem geeft een waarschuwing.
  2. **Tijdens het spel:** komt een combinatie toch bij een `Koppelen`-order, bijvoorbeeld omdat de leider geen `Splitsen`-order heeft, dan geldt die order als **gewone stop zonder koppelen**, met een nieuwsbericht. Een combinatie is ook nooit een geschikte partner voor een aankomende trein (§3.2).
- **Datamodel:** het record (§5.1) blijft per trein opgezet. Een latere uitbreiding naar meer treinen kan dus zonder dat de savegame verandert. Het veld `position` is altijd 0.

## 6. Bezet perron oprijden (PBS en realistisch remmen)

### 6.1 Beslissing bij het sein

Geïmplementeerd in fase 2. Zolang er nog geen ordervlaggen zijn (fase 3), wordt het koppeldoel gezet met het commando `SetTrainCouplingTarget` (console: `couple_approach`). Dat vult `Train::coupling_target` en de vlag `CouplingArrivingLeads`.

- **Geldig doel** (`GetCouplingApproachTarget`): het doel staat stil en volledig in een perron. Het is van dezelfde eigenaar, niet gekoppeld, en de oprijdende trein heeft een order naar dat station.
- **YAPF:**
  - Alleen het perron van het doel geldt als bestemming.
  - De eerste perrontegel op dat perron telt als "veilige" eindpositie.
  - De controle "eindpositie moet vrij zijn" wordt daar overgeslagen.
- **Gedeeltelijke perronreservering:** YAPF reserveert een perron normaal vanaf het verre einde, achteruit. Bij koppelen wordt alleen het stuk van de perroningang tot de eerste tegel waarop het doel staat gereserveerd. Bij het terugdraaien worden de tegels van het doel overgeslagen. Daarbij wordt `Train::coupling_dir` (de rijrichting het perron in) vastgelegd.
- **`ExtendTrainReservation`:** stopt normaal bij een bezette perroningang. Voor het koppelperron laat het de pathfinder het overnemen.
- **Toestemming pas bij lage snelheid:** de koppelreservering wordt alleen toegekend als de trein ten hoogste `train_coupling_speed` rijdt. Een snellere trein ziet het sein als rood en remt af. Zodra hij langzaam genoeg is, krijgt hij toestemming. Dit werkt met beide remmodellen.

### 6.2 Seinbeeld

Dit volgt de wens van de opdrachtgever. Per sein is één extra bit nodig: **"aankoppelen toegestaan"**.

- **Opslag:** `m3` bits 0–3 van rail-tegels met seinen. Die zijn vrij (`docs/landscape_grid.html`). Er is één bit per seinpositie, met dezelfde nummering als de "sein aanwezig"-bits 4–7 en de seinkleuren in `m4`. Savegames van vóór `XSLFI_TRAIN_COUPLING` versie 3 krijgen deze bits bij het laden op 0.
- **Bit zetten** (`MarkCouplingApproachSignal`): na een geslaagde padreservering waarbij de trein het perron van zijn koppeldoel reserveerde. De reservering van de trein wordt gevolgd tot dat perron, en het laatste PBS-sein in rijrichting krijgt de bit.
- **Bit wissen:** in `SetSignalStateByTrackdir`, zodra het sein rood wordt. Daar komen alle plekken langs die een PBS-sein op rood zetten. Wordt een sein verwijderd (`SetPresentSignals`), dan verdwijnt zijn bit ook.
- Het seinbeeld (de waarde van het aspect) zelf wordt **niet** hergebruikt. Remberekening en het doorgeven van seinbeelden lezen die waarde, en die mogen niet veranderen.
- **Niet ondersteund:** seinen op tunnel- en brugkoppen, en bloksein-signalering zonder PBS. Die tonen het gewone beeld.

| Situatie | Wat het sein toont | Hoe |
|---|---|---|
| Seinstijl met `COMBINED_NORMAL_SHUNT` (realistisch remmen) | **Rangeerbeeld** | **Geïmplementeerd in fase 2:** in `DetermineCombineNormalShuntModeWithLookahead` krijgt het laatste sein vóór het koppelperron het rangeerbeeld. Een routeringsbeperking die expliciet "normaal" afdwingt, gaat voor. |
| NewGRF-sein dat de nieuwe functie ondersteunt | **Wat de GRF tekent**, bijvoorbeeld groen knipperend | Bit 25 in variabele 0x18 (`param2`): "aankoppelen toegestaan". De GRF schakelt dit in met de eigenschap `signals_enable_coupling_aspect` of `railtype_enable_coupling_aspect` (feature `action0_signals_coupling_aspect` of `action0_railtype_coupling_aspect`). De GRF kan knipperen met de animatieteller (globale variabele 0x0A). |
| NewGRF-sein zonder ondersteuning | **"Let op"** | Alleen bij het tekenen wordt intern aspect 1 gebruikt ("volgende sein rood") in plaats van het opgeslagen aspect. Een GRF met extra seinbeelden krijgt daardoor aspect 2 (geel); zonder extra seinbeelden blijft het 1 (groen). Het opgeslagen seinbeeld en de remberekening veranderen niet. |
| Ingebouwde seinen | **Groen knipperend** | Besluit opdrachtgever: in de "uit"-fase wordt het groene sein met `PALETTE_TO_GREY` getekend (hele sein grijs). Er zijn dus geen nieuwe sprites nodig. |
| Ingebouwd sein, knipperen uitgezet | **Gewoon groen** | Besluit opdrachtgever. Clientinstelling `gui.flash_coupling_signals` (standaard aan), onder andere voor lichtgevoeligheid. |

**Laten knipperen:** een cache van tegels met een koppelbit (`_coupling_signal_tiles`). Die wordt bijgewerkt bij het zetten van de bit, en na het laden opnieuw opgebouwd uit de kaart. Elke 16 ticks wordt elke tegel in de cache opnieuw getekend. De fase is `(_scaled_tick_counter / 16) % 2` (elke speltick, ook bij een langere daglengte). Tegels waarvan de bit inmiddels gewist is, worden nog één keer getekend en verdwijnen dan uit de cache. Dit raakt alleen het tekenen, dus het veroorzaakt geen desync.

### 6.3 Snelheid

Er zijn twee nieuwe instellingen, te vinden onder "Beperkingen":

| Instelling | Standaard | Bereik | Geldt |
|---|---|---|---|
| `train_coupling_speed` | 40 km/u | 10–80 | vanaf de koppelreservering bij het sein tot de laatste tegel |
| `train_coupling_final_speed` | 15 km/u | 5–30 | op de laatste tegel (de laatste 16 eenheden voor het koppelpunt) |

- **Strikte limiet:** beide snelheden zijn een harde limiet in `GetCurrentMaxSpeedInfoInternal`. De vlag `CouplingSpeedLimit` wordt gezet bij het passeren van het padsein.
- **Realistisch remmen:** `ApplyCouplingLookAhead` zorgt dat de trein het perron met ten hoogste 40 km/u oprijdt, de laatste tegel met ten hoogste 15 km/u nadert, en precies op het koppelpunt stilstaat.
- **Gemeten in de test:**
  - Oorspronkelijk remmodel: de trein vertraagt voor het rode sein en passeert het met 37–40 km/u. Op het perron rijdt hij 40 km/u en op de laatste tegel 15 km/u.
  - Realistisch remmen: de snelheid zakt geleidelijk van 70 naar 40 km/u vóór het sein. Op de laatste tegel loopt hij geleidelijk terug van 40 naar 15 km/u.

### 6.4 Stoppen op het koppelpunt

- **Koppelpunt** (`GetCouplingStopLocation`): de plaats waar het midden van het voorste voertuig moet staan, zodat het precies als volgend voertuig in een keten achter het dichtstbijzijnde uiteinde van het doel staat. Het wordt gemeten vanaf het begin van het perron, net als bij `GetTrainStopLocation`.
- `GetTrainStopLocation` gebruikt `min(normaal stoppunt, koppelpunt)`.
- **Bij het stoppen** (`TrainEnterStation`) wordt de trein aangemeld voor koppelen. Het koppelen zelf gebeurt ná de tick van alle treinen (`ProcessPendingTrainCouplings`). Halverwege de bewegingslus van een trein de keten aanpassen is namelijk onveilig.
- **Kop tegen kop of staart tegen staart:** de aankomende trein wordt eerst omgedraaid (`FlipTrainForCoupling`), net zoals OpenTTD een trein omdraait. Dit is nog niet getest.
- **Mislukt het koppelen,** dan wordt het koppeldoel gewist, zodat het doel niet eindeloos blijft wachten.

### 6.5 Nooit een crash

- `CheckTrainCollision` heeft een uitzondering voor het paar oprijdende trein en doel, in beide richtingen (`IsCouplingApproachCollision`).
- Een trein waar een andere trein op afrijdt om te koppelen, blijft laden en vertrekt niet (`IsTrainBeingApproachedForCoupling` in `HandleLoading`).
- Voor alle andere treinen gelden de normale botsregels.
- **Eén oprijdende trein per wachtende trein** (`IsTrainCouplingTargetOfOtherTrain`):
  - Een trein kiest geen partner die al het doel is van een andere trein.
  - Het perron wordt niet gereserveerd als een andere trein al een pad naar hetzelfde doel heeft gereserveerd.
  - Een trein zonder gereserveerd pad laat zijn doel los zodra een andere trein dat pad wel heeft.
  - *Aanleiding:* in de save Coupler Inc. reden twee treinen uit een depot naast Breda North allebei naar dezelfde wachtende trein. De eerste koppelde, waarna de tweede zijn doel verloor terwijl hij al in het perron reed, en botste.

### 6.6 Afbreken

- Het koppeldoel wordt gewist bij koppelen, bij mislukt koppelen, en als het doel verdwijnt.
- Afbreken bij een orderwijziging, bij "force proceed", bij omkeren en bij een depotbezoek volgt in fase 3, samen met de ordervlaggen.

### 6.8 Een perron gedeeld door twee treinen

Bij koppelen (en direct na splitsen) staan twee treinen in hetzelfde perron. Op een aantal plekken ging OpenTTD ervan uit dat een perron altijd in zijn geheel door één trein is gereserveerd. Die plekken zijn aangepast:

- **`FollowReservation`:** het volgen van een reservering stopt bij de eerste perrontegel waarop een andere trein staat of die niet gereserveerd is. Anders begon YAPF bij de andere trein.
- **`IsWaitingPositionFree`:** de tegel ná een sein telt als vrij als daar het koppelperron begint. Dit speelt als het sein direct voor het perron staat.
- **`IsSafeWaitingPosition`:** perrontegels van het koppelperron gelden als veilige eindpositie. Zo probeert de trein niet voorbij het koppelpunt verder te reserveren. Dezelfde regel geldt voor de long-reserve-logica.
- **`SetRailStationPlatformReservation(false)`:** tegels waarop nog een andere trein staat, blijven gereserveerd.

Daarnaast:

- **Stoppunt:** bij koppelen geldt altijd het koppelpunt als stoppunt, ook als de order een andere stoplocatie heeft (bijvoorbeeld "dichtbij"). Bij realistisch remmen vervangt de koppelberekening de normale remberekening voor dat station.
- **Na het splitsen:** het afgesplitste stel vertrekt via de normale vertrekprocedure. Zijn order schuift voorbij het splitsstation, en het mag niet in zijn partner rijden zolang die direct vóór hem staat. Dat wordt afgedwongen in de treinlogica, vóór elke beweging.
- **Getest met de savegame van de opdrachtgever** (T-lay-out, treinstellen met cabines aan beide kanten, realistisch remmen): koppelen, splitsen, beide stellen hun eigen kant op, opnieuw koppelen bij terugkeer, en samen terug.

### 6.7 Orderlijsten van passieve stellen

Op een paar plekken doorloopt de code orderlijsten via "voorste voertuigen die eerste in hun gedeelde lijst zijn". Daar viel de lijst van een gekoppeld passief stel buiten. Het gaat om de referentietelling van orderbestemmingen en om het verwijderen van orders als een station of depot verdwijnt of infrastructuur-delen stopt. Deze plekken gebruiken nu `GetFrontAndCoupledPassiveVehicles`.

## 7. Laden, lossen, reizigers en opbrengst

### 7.1 Hoe cargodist reizigers routeert

- De linkgraph rekent met **vraag per paar herkomst–bestemming**, zowel symmetrisch als asymmetrisch.
- Het resultaat wordt omgezet in **stromen** (`FlowStat`) per station: per herkomst staat daar welk deel via welk volgend station gaat. Op dat punt valt de eindbestemming weg.
- Een vrachtpakket (`CargoPacket`) kent alleen zijn **herkomststation** (`first_station`) en, bij een overstap, zijn volgende station (`next_hop`).
- Op elk station wordt de volgende halte **geloot** volgens de stromen van dat station voor die herkomst (`FlowStat::GetVia`).
- De bestemmingen in het venster "Wachtende goederen" zijn een **schatting**. Het venster loopt de stromen recursief af (`EstimateDestinations`, `station_gui.cpp:1711`).

### 7.2 Aanpak: vooraf loten bij het instappen

De loting op splitsstation B (stroom op B voor herkomst X) wordt **vervroegd naar het instappen**. Statistisch is dat gelijk aan de normale loting op B. Het verschil is dat de reiziger dan al bij het instappen weet welk stel hij moet nemen.

1. **Elk stel heeft zijn eigen route na het splitsen.**
   - `PrepareUnload` en `LoadUnloadVehicle` bepalen `next_station` per stel, uit de eigen orderlijst en orderindex van dat stel (het record of de leider).
   - Per stel wordt ook het **vervolgstation na het splitsstation** bepaald. Dat is de eerste stop na B in de orders van dat stel.
2. **Instappen op een gedeelde stop vóór B:**
   - Voor een pakket waarvan de volgende halte op het gedeelde traject ligt, wordt vooraf geloot: `FlowStat` op B voor `first_station` → `split_hop`.
   - Het pakket gaat bij voorkeur in een wagon van het stel waarvan het vervolgstation gelijk is aan `split_hop`.
   - Zit dat stel vol, dan gaat het in een ander stel. Het pakket wisselt dan later van stel (stap 3).
   - `split_hop` wordt **niet opgeslagen**, niet in het pakket en niet in de savegame. Het wordt deterministisch berekend:
     - de basis is een hash van de pool-index van het pakket, `first_station` en het splitsstation;
     - die hash wordt omgezet naar een keuze volgens de stromen op B voor `first_station`;
     - bij het instappen en op B komt daaruit dezelfde uitkomst, zolang de stromen gelijk blijven;
     - zo is er geen desync bij het inloggen in multiplayer, en blijft het savegame-formaat van `CargoPacket` ongewijzigd.
   - De uitkomst kan veranderen als de stromen opnieuw berekend zijn, of als het pakket gesplitst of samengevoegd is (nieuwe index). Dan volgt op B een wissel van stel, of een overstap via het station.
   - Reizigers die vóór of op B uitstappen, krijgen geen `split_hop` en stappen in elk stel in.
3. **Wisselen van stel onderweg:**
   - Op elke gedeelde tussenstop, en uiterlijk op B vóór het splitsen, worden pakketten in het "verkeerde" stel direct verplaatst naar het juiste stel als daar ruimte is.
   - Dit gebeurt met een nieuwe cargo-actie, naar het voorbeeld van `CargoShift` en `VehicleCargoReroute`.
   - Er wordt niets betaald. Het aandeel van de aanvoerlijn (`feeder_share`), de reistijd en de herkomst blijven behouden.
4. **Op B:**
   - Bij gekoppelde treinen gebruikt de stap `Stage` dezelfde deterministische keuze `split_hop` in plaats van de gewone willekeurige loting. Daardoor komt de keuze overeen met die bij het instappen. Wie toch in het verkeerde stel zit, wisselt binnen de trein.
   - Daarna wordt gesplitst (§3.3). Elk stel lost en laadt volgens zijn eigen orders.
   - Wie niet kon wisselen omdat het stel vol was, stapt uit op B en neemt het andere stel als daar nog plek is, of een volgende trein. Dat is het normale gedrag bij overstappen.
   - Instappers op B stappen direct in het juiste stel.

Deze aanpak werkt voor alle soorten lading en voor elke verdeling (symmetrisch, asymmetrisch of handmatig), omdat hij alleen de stromen gebruikt. Bij een handmatige verdeling zijn er geen stromen. Dan stapt iedereen in elk stel in.
5. **Linkgraph:** cargodist moet weten dat het passieve stel na B naar D gaat. Zonder dat zijn er op B geen stromen naar D, en werkt het vooraf loten niet.
   - `LinkRefresher` loopt nu over de **hele keten**, met alleen de orders van de leider.
   - Er komt een versie per stel: een bereik van wagons en de orderlijst van dat stel.
   - Daarnaast `LastLoadStationSeparate` voor gekoppelde wagons.
   - Zonder deze aanpassing plant cargodist te weinig capaciteit voor B→D.

### 7.2a Stap A: laden en lossen per stel (fase 4)

Stap A geeft elk stel zijn eigen lading, linkgraph, opbrengst en kosten. Het vooraf loten en het wisselen van stel binnen de trein (§7.2, punten 2 tot 4) volgen in stap B. Tot die tijd stapt een reiziger die in het verkeerde stel zit op het splitsstation uit en weer in het andere stel. Dat is een gewone overstap.

- **Stel:** de keten van een combinatie bestaat uit twee stellen: van de kop tot vóór de passieve kop (de leider), en van de passieve kop tot het einde. Elke lus over "de wagons van een trein" in de lading-, linkgraph- en kostencode loopt alleen over het eigen stel (`GetCargoUnitEnd`, `GetCargoUnitFront`).
- **Stopt het passieve stel op dit station** (zijn huidige order is "laden", §3.4a):
  - bij aankomst: linkstatistiek (`VehicleIncreaseStats`), een eigen `CargoPayment` en het klaarzetten van de lading (`Stage`) met zijn eigen order en zijn eigen volgende station;
  - tijdens het laden: de wagons van het passieve stel lossen en laden volgens de order en het volgende station van het passieve stel, en betalen via zijn eigen `CargoPayment`;
  - bij vertrek: de laatste-laadstations van zijn wagons, de link-refresh (`LinkRefresher`) met zijn eigen orders, en het afrekenen van zijn `CargoPayment`. De opbrengst gaat naar het passieve stel.
- **Stopt het passieve stel hier niet** (een tussenstop van alleen de leider): de wagons van het passieve stel blijven dicht. Er wordt niets geladen of gelost.
- **Wachten:** de leider bepaalt wanneer de combinatie vertrekt. Zolang het passieve stel nog laadt of lost, wacht de combinatie. Wachten op vol laden in een order van het passieve stel telt niet mee. Vol laden wordt ook niet gereserveerd voor het passieve stel.
- **Ombouwen in het station** gebeurt niet voor het passieve stel zolang het gekoppeld is.
- **Kosten:** de leider betaalt de lopende kosten van zijn eigen stel, en het passieve stel die van zijn stel. De `running_ticks` van het passieve stel lopen mee met die van de leider.

### 7.2b Stap B: instappen in het juiste stel (fase 4)

*Gebouwd.* Dit is de uitwerking van §7.2, punt 2 tot 4:

- **Splitsroute** (`GetCouplingSplitRoute`):
  - Het splitsstation is de eerste `Splitsen`-order van de leider of van het passieve stel, langs de route van de leider.
  - Per stel wordt het volgende station na het splitsen bepaald, zonder conditionele orders te volgen.
  - Gaan beide stellen daarna naar hetzelfde station, of is dat onbekend, dan doet stap B niets.
- **Vaste keuze** (`GetCouplingSplitVia`):
  - Op het splitsstation wordt de volgende halte van een pakket gekozen met `FlowStat::GetViaDeterministic`, met een hash van het pakketnummer, het herkomststation en het splitsstation in plaats van een willekeurig getal.
  - Er wordt niets opgeslagen. De savegame verandert dus niet en er is geen desync.
- **Instappen:**
  - Laden beide stellen op een station vóór het splitsstation, dan laden de wagons van een stel geen pakketten die met het andere stel verder moeten (`StationCargoList::LoadFiltered`).
  - Is het andere stel vol voor die lading, dan mag het pakket toch mee.
- **Overstappen in de trein** (`ExchangeCargoBeforeSplit`):
  - Bij aankomst op het splitsstation, vóór het lossen, verhuizen pakketten in het verkeerde stel naar wagons van het juiste stel met dezelfde lading en vrije ruimte (`VehicleCargoList::ShiftFiltered`).
  - Er wordt niets betaald.
  - Dit gebeurt alleen op het splitsstation, niet op de tussenstops.
- **Uitstappen op het splitsstation:**
  - Het klaarzetten van de lading van beide stellen (`Stage`) gebruikt daar dezelfde vaste keuze (`CouplingSplitStagingScope`).
  - Wie toch in het verkeerde stel zit, stapt over via het station.
- **Koppelstation:**
  - Laden beide treinen op hetzelfde station, dan blijft het passieve stel na het koppelen doorladen als deel van de combinatie. Het vertrekt pas met de leider.
  - Zijn wachttijd in de dienstregeling loopt daardoor tot het vertrek.
- **Bekende beperking:** een pakket dat bij het laden wordt gesplitst of samengevoegd, krijgt een ander nummer. Zijn vaste keuze kan dan veranderen, en het stapt hooguit op het splitsstation over.

### 7.3 Opbrengst en kosten

- Bij aflevering worden de opbrengsten per wagon toegerekend aan het stel waar die wagon bij hoort (het record of de leider). Daarvoor komt een toewijzing per stel in `CargoPayment`.
- De lopende kosten worden per stel geboekt.

## 8. Depot

- **Een depotorder zonder de vlag "Gekoppelde combinatie toegestaan":**
  - Bij het **invoegen of wijzigen** van zo'n order in de lijst van een trein die op dat moment gekoppeld is, toont de GUI een waarschuwing. De order wordt wel opgeslagen.
  - Voert een combinatie zo'n order uit, dan volgt een **nieuwsbericht** "Gekoppelde combinatie rijdt depot binnen". De combinatie gaat wel naar binnen.
  - Gebruikt de speler de knop "naar depot sturen" voor een combinatie, dan volgt eerst een bevestigingsvraag.
- **Met de vlag:** er komt geen melding.
- **In het depot is de combinatie vergrendeld.** Alleen ombouwen (refit) en starten of stoppen mag.
  - Geweigerd: `CmdMoveRailVehicle`, verkopen, autoreplace en autorenew, template-vervanging en een losse wagon omdraaien.
  - Foutmelding: "Gekoppelde combinatie: alleen ombouwen en starten/stoppen mogelijk".
- **Automatisch onderhoud** (onderhoudsinterval, pech) en depotorders met alleen "service" zijn een bezoek "in en uit". Dat mag **zonder melding** en zonder vlag. De combinatie blijft daarbij gekoppeld.
- De melding en de vlag gelden alleen voor bezoeken waarbij de combinatie echt **stopt** in het depot: de order "stop in depot" of de knop "naar depot sturen".

## 9. GUI

- **Orderscherm:**
  - instellen van `Koppelen` of `Splitsen`, het partnerfilter en de leider. *Gebouwd:* deze opties staan in de dropdown "Order beheren" van een stationsorder, onder de stoplocatie. Een groep kies je in een tweede dropdown; een orderlijst kies je door op een trein te klikken. De orderregel toont bijvoorbeeld "[koppelen: elke trein, aankomende trein leidt]", "[splitsen]" of "[splitsen, verder als voorste deel]";
  - de depotvlag;
  - de gespiegelde orders, grijs weergegeven.
- **Treinscherm:**
  - een statusregel, bijvoorbeeld "Gekoppeld aan *Trein 12* tot *Station E*" of "Wacht op koppeling (nog 1:20)";
  - een combinatie-overzicht met beide treinen.
- **Voertuiglijst en eigen venster** (besluit opdrachtgever, fase 4): passieve stellen blijven zichtbaar in alle voertuiglijsten (bedrijf, groep, gedeelde orders, station, depot), met hun eigen nummer en de status "Gekoppeld aan *Trein 12*". Een klik opent hun **eigen** voertuigvenster:
  - de camera volgt de kop van het passieve stel;
  - Orders, Dienstregeling en Details werken normaal. De eigen orders blijven bewerkbaar;
  - Starten/stoppen, naar depot sturen, ombouwen, keren en klonen zijn uitgeschakeld. Die horen bij de combinatie. "Order overslaan" is ook uitgeschakeld, want de positie in de orders volgt de combinatie;
  - Op het vertrekbord opent een klik op een passief stel daarom ook zijn eigen venster.
- **Groep en statistiek:** het passieve stel blijft lid van zijn eigen groep en telt daar mee (aantal, winst, motoren), alsof er niets aan de hand is. `UpdateTrainGroupID` geeft het passieve deel van de keten de groep uit het koppelrecord. Het stel kan ook tijdens het koppelen naar een andere groep. Oude savegames waarin het passieve deel de groep van de leider had, worden bij het laden hersteld.
- **Commando's:** order-, dienstregelings-, scheduled dispatch-, naam-, onderhouds- en groepscommando's accepteren de kop van een passief stel. Orders van een passief stel kopiëren of delen naar een ander voertuig mag; orders kopiëren of delen náár een passief stel niet, net als order overslaan.
- **Gespiegelde orders:** het orderscherm en het dienstregelingsscherm van een gekoppeld passief stel tonen vóór zijn huidige order de orders van de leider tussen het laatst bezochte station van het passieve stel en het station van zijn huidige order:
  - het begin is de laatste order van de leider (terugzoekend vanaf zijn huidige order, hoogstens één ronde) naar het laatst bezochte station van het passieve stel; die order zelf telt niet mee;
  - het einde is de eerste order van de leider daarna naar het station van de huidige order van het passieve stel; ook die telt niet mee, want het passieve stel heeft daar zijn eigen regel;
  - wordt het einde niet gevonden, dan worden er geen gespiegelde orders getoond;
  - de regels zijn grijs, tonen de tekst en tijden van de leider, en zijn niet te selecteren of te bewerken;
  - in het dienstregelingsscherm staan ze direct na de reisregel naar de huidige order, zonder aankomst- en vertrektijden.
  - *Gebouwd* (`GetMirroredCouplingOrders`). Het orderscherm en het dienstregelingsscherm vertalen tussen zichtbare regels en orders. Selectie, slepen en de commando's blijven werken met de eigen orders.
- **Nieuwsberichten:**
  - koppelen mislukt omdat de partner te laat is;
  - koppelen geweigerd: te lang, te veel stellen, of het stel zou nooit meer loskomen;
  - een combinatie rijdt een depot binnen.

### 9.1 Vertrekbord bij gekoppelde vertrekken (fase 6)

Een combinatie, of twee treinen die volgens de voorspelling in hetzelfde koppelslot vertrekken, staat als **één regel** op het bord. De andere regel vervalt.

- **Hele rit samen:** de combinatie rijdt in zijn geheel naar de eindbestemming. Dan toont het bord de regel alsof het één trein is.
- **Splitst naar twee bestemmingen:**
  - bestemming: `Splitsingsstation > Doel voorste trein / Doel achterste trein`;
  - stops: de gezamenlijke stops tot en met het splitsingsstation, daarna `voorste deel: …` en `achterste deel: …`;
  - "voorste" en "achterste" gaan over de fysieke delen na het splitsen (§4.4a).
- **Splitst, maar één stel blijft staan:** het bord toont de bestemming van het stel dat doorrijdt, met de opmerking "Achterste (of Voorste) treinstel rijdt niet verder dan *Splitsingsstation*".
  - Een stel **blijft staan** als zijn volgende stationsorder na het splitsen weer bij het splitsingsstation is. Tussenliggende depot-, waypoint- en conditionele orders tellen niet mee.
  - Afrangeren naar een depot en later terugkomen om te koppelen telt dus ook als "blijft staan".

## 10. Risico's

| Gebied | Risico | Maatregel |
|---|---|---|
| Gedeelde orderlijst | Veel code loopt over `next_shared` en gaat uit van voorste voertuigen | Het record apart registreren, en alle aanroepers inventariseren |
| Scheduled dispatch | Een slot wordt alleen in `UpdateVehicleTimetable` opgeëist | Die functie expliciet voor het record aanroepen bij gespiegelde stops en bij splitsen |
| Cargo en linkgraph | Laden en de linkgraph werken per keten en met de orders van de leider | Een `next_station` per stel, een `LinkRefresher` per stel, en een nieuwe cargo-actie |
| Seinen | Het seinbeeld wordt ook gebruikt voor remmen en voor het doorgeven aan andere seinen | Een apart bit; het seinbeeld zelf niet veranderen |
| Desync (multiplayer) | Alles moet deterministisch zijn | Knipperen alleen in het tekenen; de records toevoegen aan de desync-checks |
| Savegame | Nieuwe pool en nieuwe velden | `XSLFI_TRAIN_COUPLING`, een chunk `TCPL`, het seinbit in `m3`, en controles in `AfterLoadVehicles` |
| Aannames over "voorste voertuig" | Bijvoorbeeld `vehicle_sl.cpp:622`, dat het unitnummer van niet-voorste voertuigen op 0 zet | Het unitnummer staat in het record |

## 11. Fasering en tests

1. **Fase 1 – kern:** het record, `CoupleTrains` en `SplitTrain` (hoogstens twee treinen). Een debugcommando om handmatig te koppelen en te splitsen. Savegame-ondersteuning. Het depot vergrendelen.
2. **Fase 2 – aanrijden:** de gedeeltelijke perronreservering, de snelheden van 40 en 15 km/u, het koppelpunt, de uitzondering voor botsingen, realistisch remmen en het rangeerbeeld.
3. **Fase 3 – orders:** de vlaggen, de depotvlag en de meldingen, `CheckOrders`, de conditionele variabele, de GUI en de JSON-export van orders. *Gebouwd.* Nog niet gedaan: een melding bij "alle voertuigen naar depot" vanuit een voertuiglijst, en de volgordecontrole bij het invoegen van de orders van een ander voertuig.
4. **Fase 4 – dienstregeling en cargo:** gespiegelde orders, de tick en vertraging van het record, scheduled dispatch, vertrekborden, `next_station` per stel, overstappen in de trein, de linkgraph en de opbrengst per stel. *Gebouwd:* de dienstregeling van het passieve stel (§3.4a), vertrekborden, het eigen venster en de groep van het passieve stel, en de gespiegelde orders (§9). Daarna gebouwd: lading per stel, stap A en B (§7.2a, §7.2b).
5. **Fase 5 – seinbeeld:** knipperende seinen, de recolour-sprites, de groen-geel-variant en de NewGRF-bit 25 met documentatie in `newgrf-additions.html`.
6. **Fase 6 – koppelslot:** de slotvlag "Koppelen", het partnerfilter "Zelfde vertrekslot" (§3.8) en het samengevoegde vertrekbord (§9.1). *Gebouwd:* de slotvlag, het partnerfilter en de padzoeker. Nog niet gebouwd: het samengevoegde vertrekbord.

**Testscenario's:**

- Twee orderlijsten: koppelen op B, splitsen op E, en beide gaan verder volgens hun eigen dienstregeling.
- Eén gedeelde orderlijst: A→B met twee stellen, B→C met één stel.
- A–B gedeeld, daarna B–C en B–D, met cargodist: reizigers voor C en D eindigen na B in het juiste stel.
- De partner is te laat: beide treinen rijden alleen verder.
- Kop tegen kop koppelen en splitsen in een kopstation.
- Een trein van 2-2 koppelt met een trein van 3 tot 2-2-3. Bij het splitsen komen precies 2-2 en 3 terug.
- Een tweede `Koppelen`-order vóór een `Splitsen`-order wordt geweigerd. De orderlijst van een gekoppelde trein blijft wel vrij te bewerken. Een combinatie bij een `Koppelen`-order stopt gewoon en geeft een nieuwsbericht.
- Realistisch remmen met snelle treinen: niet doorschieten, geen crash, en ten hoogste 15 km/u op de laatste tegel.
- Depot met en zonder de vlag, en controleren dat de vergrendeling werkt.
- Opslaan en laden midden in een aanrijding en midden in een gekoppeld traject.
- Multiplayer: controle op desync.

## 12. Open vragen

Er zijn geen open vragen meer.

- **V1 (opgelost):** een NewGRF-sein zonder ondersteuning toont geel (§6.2).
- **V2 (opgelost):** service "in en uit" mag zonder melding. Stoppen in het depot valt onder de regel met melding en vlag (§8).
