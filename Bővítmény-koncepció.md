A fizetőoldal az API 1.0 verzióban támogatja a „bővítményeket”. A bővítmények lehetővé teszik az Ön számára fontos – de más kereskedők szempontjából esetleg zavaró – további paraméterek lekérdezését. A bővítmények egymástól függetlenek, és egyszerre több bővítmény is használható. Kérjük, hogy az adott bővítmény(ek) aktiválása érdekében írjon a [saleskhpos@kh.hu](mailto:saleskhpos@kh.hu) vagy a [khpos@kh.hu](mailto:khpos@kh.hu) e-mail címre.

Technikai szempontból a bővítmények nagyobb rugalmasságot biztosítanak, mint az API (API: alkalmazásprogramozási felület) alapstruktúrájába beépített módosítások, mivel a bővítmények nem befolyásolják az alapvető API műveletek titkosított aláírását. Minden bővítményhez külön aláírás tartozik, melynek feldolgozása során a fizetőoldal ellenőrzi a kereskedői kéréseket, és ugyanígy a kereskedő is ellenőrzi a kapott válaszokat.

A bővítmények nem külön API műveletek, hanem átlátható módon, a már meglévő API működésbe integrálva működnek, és mindegyikhez saját aláírás tartozik (ahogy azt fentebb említettük). A technikai részletekről többet megtudhat az egyes bővítményekről szóló ismertetők, illetve az ott szereplő konkrét példák segítségével. 

### Jelenleg elérhető bővítmények / Currently available extensions

[Dátum és idő adatok az autorizációhoz / Exact date and time of transaction authorization](Dátum-és-idő-adatok-az-autorizációhoz/Exact-date-and-time-of-transaction-authorization)

[Adatok Oneclick fizetéshez / Card data for OneClick Payment](Adatok-Oneclick-fizetéshez/Card-data-for-OneClick-Payment)

[Adatok egyszerű fizetéshez / Card data for Basic Payment](Adatok-egyszerű-fizetéshez/Card-data-for-Basic-Payment)