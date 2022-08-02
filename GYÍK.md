### Elfogadhatunk EUR fizetéseket? 

Természetesen, amennyiben Ön EUR elfogadásra szerződött a webshopjával. A bejövő fizetéseket az Ön EUR számláján írjuk jóvá. A pénznemeket és a számlákat a szerződésben határozzuk meg. Ha bármilyen változtatásra van szüksége a számla vagy a szolgáltatás beállításával kapcsolatban, kérjük, írjon a [saleskhpos@kh.hu](mailto:saleskhpos@kh.hu) vagy a [khpos@kh.hu](mailto:khpos@kh.hu) email címre.

### Mely pénznemek támogatottak? 

A fizetőoldal jelenleg HUF, EUR, USD pénznemekben fogad el fizetéseket.
A pénznemek és számlák meghatározása a szerződésben történik. Ha bármilyen változtatásra van szüksége a számla vagy a szolgáltatás beállításában, kérjük, írjon az [saleskhpos@kh.hu](mailto:saleskhpos@kh.hu) vagy a [khpos@kh.hu](mailto:khpos@kh.hu) email címre.

### Hogyan garantálhatja az online fizetések biztonságát?

Az ügyfelek és a fizetőoldal közötti kommunikáció a szabványos https kapcsolat használatával biztosított. A integrációs interfészen titkosítási kulcsok használata szükséges, amelyek mindkét irányban aláírják a továbbított üzeneteket, azaz a fizetőoldal biztos lehet abban, hogy a kereskedővel kommunikál (és nem egy hackerrel), a kereskedő pedig ellenőrizni tudja a banki üzenetek hitelességét. 
A tranzakció támogatja a Visa és a Mastercard  által elvárt 3D Secure a kártyabirtokos hitelesítésére használt technológiát.

### Mi az a 3D-Secure?

A 3D-Secure a kártyás fizetésekesetében [authentikálásra használt ](Fizetés-hitelesítése)
  technológia, amely megfelel az Európai Unió [PSD2](https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32015L2366&from=EN)) irányelvének.

A Visa és a Mastercard által kifejlesztett biztonsági technológia. Minden bizalmas kártyabirtokosi adatot a webshopon kívül dolgoznak fel, és (amennyiben a kibocsátó támogatja) az ügyfélnek hitelesítenie kell a tranzakciót (pl. az ügyfél telefonjára szöveges üzenetben küldött egyszeri kóddal és egy tudása alapú kóddal). A technológia Mastercard SecureCode és Verified by Visa néven is ismert.

### Hogyan kezelhetjük a tranzakciókat? 

A fizetőoldalról, valamint a fizetési terminálokról (kivéve softpos) származó összes tranzakció a [K&H POS 24](https://mange.khpos.hu) rendszerben ellenőrizhető (a hozzáférési adatokért ellenőrizze a szerződését).

### Az eredeti megrendelésnek csak egy részét szállítottuk ki az ügyfélnek. Hogyan téríthetjük vissza a pénzt?
Kérjük, használja a [`payment/refund`](Basic-Methods#payment-refund-operation)  API műveletet a részleges visszatérítés kezdeményezéséhez. 


### Okostelefonokhoz és táblagépekhez is biztosítanak fizetőoldalt?

Természetesen. Önnek semmit sem kell változtatnia az Ön oldalán, a fizetőoldal érzékeli az ügyfél készülékét, és automatikusan alkalmazkodik hozzá. 

### Mikor írják jóvá az összeget a bankszámlánkra?

A kereskedőtől érkező fizetéseket a következő munkanap során írjuk jóvá 

### Szükség lesz-e a technikai megvalósítás módosítására, ha a jövőben új funkciókat vezetnek be?

Mivel a fizetőoldal API-ja fokozatosan fejlődik, nem kell azonnal frissítenie az új verzióra. Hosszabb távon azonban egyes szolgáltatások megszűnnek, vagy esetleg egyes funkciókat kötelezővé tesznek a kártyatársaságok. Ilyen esetekben előzetesen tájékoztatjuk Önt arról, hogy frissítenie kell az integrált megoldását.  

### Hogyan importálhatjuk a tranzakciókra vonatkozó információkat a számviteli rendszerünkbe? 

Szerződéskötéskor kérje a megfelelő formátum beállítását. Jelenleg txt formátumban tud tovább feldolgozható file-t kérni. melyet a K&H POS 24-ből lehet letölteni. a file formátum leírását a K&H Pénzforgalmi szolgáltató weboldalán találja (khpos.hu). 

### Lehetséges, hogy előre engedélyezzük a tranzakciót, és csak akkor terheljük meg az ügyfél számláját, amikor elküldjük az árut?

Igen. Minden egyes tranzakciót meg lehet jelölni, hogy nap végén vagy később kerüljön sor a pénz automatikus utalására. Ha úgy dönt, hogy a tranzakciót később küldi be feldolgozásra akkor azzal legfeljebb 7 napot tud várni - tranzakciót 7 napon belül kell végrehajtania. A tranzakciót az eAPI segítségével a webáruháza back-end rendszeréből végezheti el.


### Az ügyfél panaszkodik, hogy nem tud online fizetni az Ön fizetőoldalán. Mi lehet a probléma oka?

Tapasztalataink és adataink alapján az ügyfelek nagyon gyakran olyan kártyákat használnak, amelyek internetes fizetésekhez nem engedélyezettek. Ilyen esetben az ügyfélnek kapcsolatba kell lépnie a kártyáját kibocsátó bankkal, és aktiválnia kell az internetes fizetést.

### Elfogadhatok kártyákat az üzletemben vagy az átvételi helyen is? 

Természetesen igen. Szívesen felajánlunk Önnek egy fizetési terminált a fizetőoldal kiegészítéseként.