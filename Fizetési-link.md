
A fizetési link lehetővé teszi a vásárló számára, hogy a fizetési oldalon keresztül fizessen olyan vásárlásokat, amelyek során nem megy keresztül a tipikus webáruházi vásárlási folyamaton. **A kereskedő kezdeményezi a fizetést a fizetési oldalon. Ennek következtében a kereskedő kap egy fizetési linket, amelyet az adott pillanatban a legjobb módon - e-mailben, SMS-ben vagy a számlára nyomtatott QR-kódként vagy link formátumban - eljuttat a vásárlóhoz.** A fizetési link megnyitása után a vásárló a kereskedő fizetési oldalán valamennyi aktív fizetési móddal fizethet.

## Mikor érdemes használni a Fizetési linket?

Természetesen szabadjára engedheti a fantáziáját, valamint az üzleti igényeit. Tehát csak néhány javaslat az fizetési link használatára:
* számlák vagy előlegszámlák kiállításakor
* amennyiben az ügyfél hívásakor a call centerben fizetni kell
* amikor egy ügyféltől egy magasabb árat eredményező további rendelésváltoztatásért kell fizetést kapnia.

És van még egy esetValamint: ha nincs webáruháza, és nem szeretne eAPI fizetési átjárókat implementálni a belső rendszereibe (pl. az ügyfelek kiszolgálására a call centerben). A Fizetési link "kézzel" is kezdeményezhető létrehozható a [K&H POS 24](https://manage.khpos.hu) adminisztrációs rendszerben. Az eredmény ismét szintén egy fizetési link lesz, amellyel ügyfele fizet - és egyáltalán nem veszi észre, hogy a fizetés indítása kézzel történt.

## Hogyan működik az Fizetési link a webáruházamban/rendszeremben?

Ha tudja, hogy az ügyfélnek mennyit kell fizetnie, kezdeményezhet egy tranzakciót a fizetési oldalon. A "normál" fizetéskor az oldalonak küldött adatokon kívül (összeg, a rendelés száma a párosításhoz, a kosárban megjelenítendő részletek stb.) beállíthat egy Fizetési link érvényességet is, legfeljebb 60 napos időtartamban. Ezen idő elteltével a fizetési lehetőség már nem lesz aktív. A fizetési oldalról oldaltól kap egy fizetési linket (az eAPI `customerCode`-ban), amely azonosítja a fizetést az ügyfél számára. A kód hatjegyű, és számokat és betűket egyaránt tartalmaz. Ezzel befejeződött a kommunikáció a fizetési oldallal, és most már csak a fizetési linket kell eljuttatnia az ügyfélhez a `(https:/pay.khpos.hu/)pay-by-link/{customerCode}` formájában. A kézbesítési módot nem korlátozzuk. Attól függ, hogy Ön hogyan használja a Fizetési linket, hogy a kódot e-mailben, SMS-ben vagy, számlán nyomtatva küldi-e el, és hogya linkként vagy például QR-kódként küldi-e el-.

Amikor a vásárló megnyit egy fizetési linket, közvetlenül a fizetési oldalra érkezik, mintha a webáruházból irányították volna át. Az ügyfél minden fizetési módot használhat, melyek a fizetési oldalon elérhetőek (azaz közvetlenül az oldalonál választhat a kártyás és a fizetési módok között). A fizetés befejezése után az ügyfél átirányításra kerül a webáruházba, amely ezután értesül a fizetés eredményéről. A fizetési link a lejáratáig (max. 60 nap, lásd fentebb a fizetés beállítását) vagy a tranzakció kifizetéséig - attól függően, hogy melyik következik be előbb - aktív. Ha a vásárló véletlenül vagy tévedésből nyitja meg a fizetési linket, vagy a fizetés elutasításra kerül, a fizetési link továbbra is érvényes, és a vásárló a fizetési link lejáratáig visszatérhet a fizetésre.

## Fizetési link manuális létrehozása

Ha a Fizetési linket manuálisan hozza létre a [K&H POS 24] [(](https://manage.khpos.hu/)https://manage.khpos.hu) alkalmazásban, akkor a webáruházba való visszatérés nélkül is kiválaszthatja a fizetési módot. Ez a lehetőség akkor alkalmas, ha nincs a fizetési oldlallal integrált rendszere, és a vásárlónak nincs hová "visszatérnie". Ekkor kézzel kell ellenőriznie a fizetett tranzakciókat a [K&H POS 24](https://manage.khpos.hu) alkalmazásban.

## Fizetési link hitelesítés

Abban a pillanatban, amikor az ügyfél megnyitja a fizetési linket, a hitelesítés ugyanúgy történik, mint a szokásos [alapfizetés](Basic-Payment) esetében. Fizetési link létrehozásakor a fizetési oldalonak ugyanazokat a [Vásárlási metaadatokat](Purchase-metadata) kell megadni, mint a közös [alapfizetés](Basic-Payment) esetében.

## Hogyan valósítjuk meg az fizetési linket?

Az fizetési link nem igényel új API-módszereketfunkciót. Csak Aa [`payment/init`](Basic-Methods#payment-init-operation) funkciómódszerek kibővített paraméterei szolgálják ki. Az `customerCode`-ot átadási kódot a [`payment/init`](Basic-Methods#payment-init-operation) hívás válaszának részeként kapja meg.


## Mit kell még tudni az fizetési linkről?

### Mik a díjak?
Ugyanaz, mint a fizetésnél, amikor a vásárlót átirányítják a webáruházból. Az Egyedi fizetésért nem kell külön díjat fizetni.

### Hogyan kapom meg az fizetési linket?
Fizetési link használatához szerződést kell módosítani, vagy első szerződéskötéskor azonnal igényelni. Kérjük, lépjen velünk kapcsolatba a [saleskhpos@kh.hu](mailto:saleskhpos@kh.hu) vagy a [khpos@kh.hu](mailto:khpos@kh.hu) e-mail címek egyikén.