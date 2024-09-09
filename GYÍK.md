## Hasznos információk / Small useful information

| Magyar| English
|:-:|---
|**Kosár tartalom** javasoljuk paraméterként a teljes összeget (végösszeget) megjeleníteni - jelenleg max. két termék adható meg - a megadott paraméter(ek) a fizetési felületen megjelennek! Ennek figyelembevételével kell megadni az értéket.|**Cart content** we recommend to display the total amount (final amount) as a parameter - currently max. two products can be entered - the given parameter(s) will be displayed in the payment interface! The value should be entered taking this into account.
|**Google ID**  a Google Pay Business Console-on belül, a cégprofiljában található: [Google Pay Business Console](https://pay.google.com/business/console/)|**Google ID**  located within Google Pay Business Console. Look at [Google Pay Business Console](https://pay.google.com/business/console/) website.
|**vPOS ID** az új API-ban csak a vPOS ID használatos! M1XXXXXXXX (minden esetben M1+8karakter.|**vPOS ID** Only the vPOS ID is used in the new API! M1XXXXXXXXXXXX (in all cases M1+8 character).
|**Kulcs generálás** kulcs generáláshoz vPOS ID-t és a szerződött technikai email címet kell használni, nem a Merchant ID-t (MID).|**Key generation** To generate a key you must use vPOS ID and the contracted technical email address, not the Merchant ID (MID).
|**ÉLES kulcs generálás** Éles kulcsot csak az éles környezet aktiválása után lehet generálni, részeletek a    [A kulcsgenerálás](https://github.com/khpos/Payment-gateway_HU/wiki/A-kulcs-gener%C3%A1l%C3%A1s) weboldalon.|**Production key generation** Production key can only be generated after activating the live environment Find more detail on  [Key generation](https://github.com/khpos/Payment-gateway_EN/wiki/Generating-a-key) webpage.
|**POS24 belépés** A fejlesztőnek a kereskedő tud hozzáférést adni a POS24 alkalmazáshoz.  [POS24](https://khpos.hu/KH-POS24-alkalmazas) weboldalon.|**POS24 login** Production key can only be generated after activating the live environment Find more detail on  [POS24](https://khpos.hu/KH-POS24-alkalmazas) webpage.
|**Banner** megjelenítendő banner   [K&H PS Banner](https://khpos.hu/sw/static/file/Magyar_webshop_cimke.pdf).|**Banner** banner to be displayed [K&H PS Banner](https://khpos.hu/sw/static/file/Angol_webshop_cimke.pdf).
|**Email sikeres tranzakcióról** 1. Sikeres tranzakció esetében kereskedő alkalmazása jelenítse meg a banki tranzakció sikerességét a webáruházba történő visszatéréskor . 2. Sikeres tranzakció esetében igazoló emailt kell küldeni a vásárló részére az alábbi kötelező elemekkel. - e-mail tartalma (pay_id, összeg (amount), valutanem (ccy), banki engedélyszám (auth code), kereskedő (elfogadó) cégszerű neve, kereskedő (elfogadó), internet címe, áru/szolgáltatás megnevezése)|**Email about successful transaction** 1.In case of a successful transaction, merchant application should display the success of the bank transaction when returning to the webshop. 2.In case of a successful transaction, a confirmation email will be sent to the customer with the following mandatory elements. - email content (pay_id, amount, currency (ccy), bank authorisation number (auth code), company name of merchant (acquirer), merchant (acquirer), internet address of the acquirer, description of goods/services).


### Elfogadhatunk EUR fizetéseket? 

Természetesen, amennyiben Ön EUR elfogadásra szerződött a webshopjával. A bejövő fizetéseket az Ön EUR számláján írjuk jóvá. A pénznemeket és a számlákat a szerződésben határozzuk meg. Ha bármilyen változtatásra van szüksége a számla vagy a szolgáltatás beállításával kapcsolatban, kérjük, írjon a saleskhpos@kh.hu vagy a khpos@kh.hu email címre.

### Mely pénznemek támogatottak? 

A fizetőoldal jelenleg HUF, EUR, USD pénznemekben fogad el fizetéseket.
A pénznemek és számlák meghatározása a szerződésben történik. Ha bármilyen változtatásra van szüksége a számla vagy a szolgáltatás beállításában, kérjük, írjon az saleskhpos@kh.hu vagy a khpos@kh.hu email címre.

### Hogyan garantálhatja az online fizetések biztonságát?

Az ügyfelek és a fizetőoldal közötti kommunikáció a szabványos https kapcsolat használatával biztosított. A integrációs interfészen titkosítási kulcsok használata szükséges, amelyek mindkét irányban aláírják a továbbított üzeneteket, azaz a fizetőoldal biztos lehet abban, hogy a kereskedővel kommunikál (és nem egy hackerrel), a kereskedő pedig ellenőrizni tudja a banki üzenetek hitelességét. 
A tranzakció támogatja a Visa és a Mastercard  által elvárt 3D Secure a kártyabirtokos hitelesítésére használt technológiát.

### Mi az a 3D-Secure?

A 3D-Secure a kártyás fizetésekesetében [authentikálásra használt](Fizetés-hitelesítése)
  technológia, amely megfelel az Európai Unió [PSD2](https://eur-lex.europa.eu/legal-content/HU/TXT/PDF/?uri=CELEX:32015L2366&from=EN) irányelvének.

A Visa és a Mastercard által kifejlesztett biztonsági technológia. Minden bizalmas kártyabirtokosi adatot a webshopon kívül dolgoznak fel, és (amennyiben a kibocsátó támogatja) az ügyfélnek hitelesítenie kell a tranzakciót (pl. az ügyfél telefonjára szöveges üzenetben küldött egyszeri kóddal és egy tudása alapú kóddal). A technológia Mastercard SecureCode és Verified by Visa néven is ismert.

### Hogyan kezelhetjük a tranzakciókat? 

A fizetőoldalról, valamint a fizetési terminálokról (kivéve softpos) származó összes tranzakció a [K&H POS 24](https://mange.khpos.hu) rendszerben ellenőrizhető (a hozzáférési adatokért ellenőrizze a szerződését).

### Az eredeti megrendelésnek csak egy részét szállítottuk ki az ügyfélnek. Hogyan téríthetjük vissza a pénzt?

Kérjük, használja a [`payment/refund`](Basic-Methods#payment-refund-operation) API műveletet a részleges visszatérítés kezdeményezéséhez. 

### Okostelefonokhoz és táblagépekhez is biztosítanak fizetőoldalt?

Természetesen. Önnek semmit sem kell változtatnia az Ön oldalán, a fizetőoldal érzékeli az ügyfél készülékét, és automatikusan alkalmazkodik hozzá. 

### Mikor írják jóvá az összeget a bankszámlánkra?

A kereskedőtől érkező fizetéseket a következő munkanap során írjuk jóvá. 

### Szükség lesz-e a technikai megvalósítás módosítására, ha a jövőben új funkciókat vezetnek be?

Mivel a fizetőoldal API-ja fokozatosan fejlődik, nem kell azonnal frissítenie az új verzióra. Hosszabb távon azonban egyes szolgáltatások megszűnnek, vagy esetleg egyes funkciókat kötelezővé tesznek a kártyatársaságok. Ilyen esetekben előzetesen tájékoztatjuk Önt arról, hogy frissítenie kell az integrált megoldását.  

### Hogyan importálhatjuk a tranzakciókra vonatkozó információkat a számviteli rendszerünkbe? 

Szerződéskötéskor kérje a megfelelő formátum beállítását. Jelenleg txt formátumban tud tovább feldolgozható file-t kérni. melyet a K&H POS 24-ből lehet letölteni. a file formátum leírását a K&H Pénzforgalmi szolgáltató weboldalán találja (khpos.hu). 

### Lehetséges, hogy előre engedélyezzük a tranzakciót, és csak akkor terheljük meg az ügyfél számláját, amikor elküldjük az árut?

Igen. Minden egyes tranzakciót meg lehet jelölni, hogy nap végén vagy később kerüljön sor a pénz automatikus utalására. Ha úgy dönt, hogy a tranzakciót később küldi be feldolgozásra akkor azzal legfeljebb 7 naptári  napot tud várni – tehát  a tranzakciót 7 napon belül kell be kell küldeni az eAPI segítségével. A tranzakciót az eAPI segítségével a webáruháza back-end rendszeréből végezheti el.


### Az ügyfél panaszkodik, hogy nem tud online fizetni az Ön fizetőoldalán. Mi lehet a probléma oka?

Tapasztalataink és adataink alapján az ügyfelek nagyon gyakran olyan kártyákat használnak, amelyek internetes fizetésekhez nem engedélyezettek. Ilyen esetben az ügyfélnek kapcsolatba kell lépnie a kártyáját kibocsátó bankkal, és aktiválnia kell az internetes fizetést.

### Elfogadhatok kártyákat az üzletemben vagy az átvételi helyen is? 

Természetesen igen. Szívesen felajánlunk Önnek egy fizetési terminált a fizetőoldal kiegészítéseként.