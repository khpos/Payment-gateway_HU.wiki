## Üdvözöljük a K&H Pénzforgalmi Szolgáltató új online fizetőoldalán!

:arrow_right:  _Kérjük a jobb oldali tartalomjegyzéket használja navigációhoz_
_ 

A K&H Pénzforgalmi Szolgáltató új online fizetési megoldást vezet be, amely jelentősen kibővíti az Ön webáruházában vagy mobilalkalmazásában, az ügyfelek fizetési tranzakcióinak kényelmes lebonyolítására vonatkozó lehetőségeket . 
Az új payment gateway / fizetőoldal teljes mértékben kiváltja a jelenlegi változatát, új kereskedői API-t és új fizetési módokat vezet be. 

## Új fizetőoldali / payment gateway API

Az új API lehetővé teszi az online fizetési tranzakciók kezelését a kezdeményezéstől a visszatérítésig. Üzleti igényei alapján kiválaszthatja, hogy mely API-módokat kívánja megvalósítani. Dönthet úgy is, hogy elsőként csak az egyszerű fizetési módokat implementálja, ehhez utóbb  könnyen hozzáadhatók az újabb fizetési módozatok. Az új API a PSD2 online fizetési hitelesítés kereskedőkre gyakorolt hatását is minimalizálja, a lehető legnagyobb mértékben egyszerűsítve azt. 

Kérjük, tekintse meg a fizetőoldal által biztosított API-módok listáját. Az alapszintű fizetések megvalósításhoz használja a [`payment/init`](Basic-Methods#payment-init-operation) tranzakció kezdeményezéshez, 
[`payment/process`](Basic-Methods#payment-process-operation) a fizetési folyamat tényleges megkezdéséhez és a [`payment/status`](Basic-methods#payment-status-operation) a tranzakció státuszának lekérdezéséhez. 
További fizetési módok (például az Apple Pay és a Google Pay gombok) közvetlen integrálása a webáruházak front-endjébe további API-módok implementálását teszi szükségessé.

Az API-n történő kommunikáció biztonsági okokból aláíráshoz kötött. Kérjük, olvassa el a teljes dokumentációt arról, hogyan szükséges aláírni a kérelmet és miként validálandó a válaszüzenetben beérkező  aláírás.

## Elérhető fizetési módok 

### Kártyás fizetés 

A payment gateway—en / fizetőoldalon történő egyszerű fizetés az alapvető és [legegyszerűbb fizetési mód] (Egyszerű-Fizetés) a K&H Pénzforgalmi Szolgáltató online fizetőoldalán. Miután a vásárlót átirányította a webshopból  a fizetőoldalra, a fizetőoldal gondoskodik a teljes fizetési folyamatról, és a kereskedőnek csak várnia kell, hogy a vásárló (visszairányítással) visszatérjen a webáruházba.
Az általánosan elfogadott kártyamárkák a következők: Visa, Visa Electron, VPay, MasterCard, MasterCard Debit és Maestro. 

### OneClick - tárolt kártya adatok a gyors fizetéshez 

A [OneClick fizetés](OneClick-fizetés) lehetővé teszi a törzsvásárlók számára, hogy lényegesen kényelmesebben és gyorsabban fizessenek. Az első fizetés alkalmával (regisztráció esetén) az ügyfél a webshop oldalán hozzájárul a kártyaadatainak fizető oldalon történő eltárolására, valamint a következő vásárlási tranzakciónál a „mentett kártyával történő fizetés” opciót választva engedélyt ad a további fizetés(ek) a már tárolt kártyadattal történő végrehajtására, a hozzájárulás és megfelelő kártya fizetési azonosító (PAY id) tárolása a regisztrált felhasználó adatai között a webshop feladata. Ezt követően a webshop a regisztrációs fizetést a szokásos módon végzi el (átirányítás a fizetőoldalra, vásárló általi  kártyaszám, érvényesség, CVC megadása, fizetési hitelesítés 3D Secure használatával). Minden egyes következő fizetésnél a vásárló csak annyit jelez, hogy az előző vásárlásnál használt kártyát szeretné használni (több kártya esetén célszerű a kártyáknak nevet adni a webshopban, az ügyfélélmény növelése érdekében. A mentett kártyaadattal történő fizetések esetén a kommunikáció a fizetőoldallal a háttérben zajlik, anélkül, hogy a kártyaszámot újra be kellene írni. 

### Apple Pay

[[img/shared/apple-pay/apple_pay_logo.png | height=38px]] 

Az [Apple Pay](Apple-Pay)  a fizetési terminálokon elérhető egyértintéses fizetésekről ismert, ahol telefonnal vagy az Apple Watchal is lehet fizetni. Az iPhone-ra, iPadre és Apple Watch-ra betokenizált kártyák online fizetésre is használhatók. A K&H Pénzforgalmi Szolgáltató online fizetőoldala már készen áll az Apple Pay online fizetések feldolgozására. A fizetés közvetlenül a webáruházban történik (online vagy a natív mobil iOS-alkalmazásban) - tehát a rendszer nem irányítja át a vásárlót a payment gateway-re / fizetőoldalra, ami tovább egyszerűsíti és felgyorsítja az Apple Pay fizetést. 

### Google Pay

[[img/shared/google-pay/google-pay-logo.png | height=30px]]

[Google Pay](Google-Pay)™ egy kényelmes módja az áruk és szolgáltatások kifizetésének az Ön webáruházában vagy Android mobilalkalmazásában. Ügyfelei ugyanazokkal a kártyákkal fizethetnek, mint amelyeket az üzletekben az egyérintéses terminálokon használnak. Ügyfeleinek nem kell újra beírniuk a kártyaszámot, a fizetés hitelesítésére közvetlenül az Android telefonon kerül sor, anélkül, hogy a 3D Secure rendszerben a fizetés további hitelesítésére lenne szükség. Ez a két funkció teszi a Google Payt az egyik legkényelmesebb fizetési móddá.

### Tranzakciók kezelése

Minden sikeres fizetés a következő munkanapon kerül kifizetésre az Ön bankszámlájára. Részletes tranzakciós kimutatások állnak rendelkezésre a fizetések egyeztetéséhez. A kimutatások formátuma nem változik az új fizetőoldal bevezetésével. 
Bármely fizetés visszatéríthető a [`fizetés/visszatérítés`](Basic-Methods#payment-refund-operation) művelettel (részben is, több alkalommal is, az eredeti fizetés összegéig) a sikeres fizetési engedélyezést követő 12 hónapon belül.
A fizetőoldal lehetővé teszi azt is, hogy [az ügyfélnek az engedélyezett és a fizetéskor hitelesített összegnél alacsonyabb összeget számítson fel](Collecting-partial-card-payment) . Az engedélyezett összeg 7 napig zárolásra kerül az ügyfél számláján, azaz a kereskedő számára a fizetés erre az időszakra garantált. Jellemzően olyan helyzetekben fog alacsonyabb összegű elszámolást alkalmazni, amikor a vásárlás pontos összege nem ismert előre. Ez vonatkozhat például az olyan online élelmiszervásárlásra, amikor súly alapján elszámolt áruk is a vásárlás részét képezik.

## Támogatott API verziók

Az új API a kereskedő és a fizetőoldal közötti kommunikáció jelenét és jövőjét képviseli. Mielőtt integrálná a fizetőoldalt webáruházába vagy mobilalkalmazásába, kérjük, tekintse meg a webáruház és a fizetőoldal közötti kommunikációt bemutató teljes eAPI dokumentációt, nézze meg, hogyan szimuláljon különböző tranzakciós státuszokat és milyen tesztkártyákat használjon.

A jelenleg támogatott verzió az 1.0. A fizetőoldal integráció régi API-ja, amelyet a K&H Pénzforgalmi Szolgáltató  2020 novembere és 2022 júliusa között biztosít, még működik, de a közeljövőben kivezetésre kerül. Javasoljuk, hogy mindig a legújabb API-verziót használja.

| eAPI verzió | Bevezetett | Nem ajánlott | Visszavont | Új funkciók és változások
|:---:|:---:|:---:|:---:|:---:
| 1.0 | 07/2022 | n/a | n/a | Új online fizetőoldal.

Új implementáció esetén javasoljuk, hogy mindig a legújabb elérhető API-verziót válassza.

| Funkció | Hívás| 1.0 
|:---|:---:|:---:
| Egyszerű fizetés |`payment/init`|✔️
| OneClick fizetés |`payment/oneclick`|✔️
| Apple Pay |`applepay/init`|✔️
| Google Pay |`googlepay/init`|✔️
| Tranzakció sztornózása |`payment/reverse`|✔️
| A tranzakció manuális zárása és elküldése elszámolásra és a részleges fizetés beszedése  |`payment/close`|✔️ 
| Tranzakció-visszatérítés |`payment/refund`|✔️
| A fizetőoldal elérhetőségének ellenőrzése |`echo`|✔️
| Ügyfél ellenőrzése |`echo/customer`|✔️

## Csak szeretné kipróbálni, hogyan működik a fizetőoldal?

A webáruház és az eAPI fizetőoldal közötti kapcsolat integrálásához és teszteléséhez a kereskedő számára rendelkezésre áll egy integrációs környezet (iGateway néven), amely a `https://iapi.iplatebnibrana.csob.cz`címen fut. **Az iGateway nem más, mint egy nyílt homokozó, ahol játszhat - nincs szerződés és nincsenek bonyodalmak.** A dokumentációt és a titkosítási kulcsgeneráló eszközt itt találja a Git-en, ahol kipróbálhatja fizetőoldalunkat.   

Ebben a környezetben a 3DS hitelesítés és a fizetés engedélyezése a szimulátorral szemben történik (ezért kérjük, használja [ezeket a kártyák](Test-cards-and-credentials)). A fizetőoldal funkcionalitása, beleértve az eAPI-t és a felhasználói felületet is, megegyezik az éles környezettel. Nemcsak a webáruházból a fizetőoldalra és vissza történő átváltást tesztelheti (paraméterek átadása az API segítségével), hanem a fizetőoldal végső megjelenését is - a kereskedő logójának és elérhetőségeinek megjelenítését, a kosár megjelenítését és a színösszeállítást.