A fizető oldalon történő fizetés a K&H payment gateway-en / fizető oldalon történő fizetés alapvető és legegyszerűbb módja. Miután az ügyfelet átirányította a fizetőoldalára, a payment gateway gondoskodik a teljes fizetési folyamatról, és a kereskedőként csak arra kell várnia, hogy a vásárló visszairányításra kerüljön a webáruházba.

## Fizetési módok

A payment gatewayhez történő átirányítás után az ügyfél fizethet bankkártyával (megadva annak adatait – kártyaszám, érvényesség és CVC kód), vagy választhatja az [Apple Pay](Apple-Pay) / [Google Pay](Google-Pay) mobiltárcák használatát. A különböző fizetési módok elérhetősége a szerződött szolgáltatások beállításaitól függ. Ha úgy érzi, hogy beállítása nem megfelelő, vagy szeretne több fizetési módot kínálni ügyfeleinek, kérjük, lépjen kapcsolatba velünk, írjon a saleskhpos@kh.hu vagy khpos@kh.hu email címre. 

Ha a Vpost/ fizetési felületet mobilalkalmazásban (Android / iOS) nyitja meg, ne használja a WebView technológiát. A Vpost/ fizetési felület teljes körű működéséhez az alkalmazásban olyan technológiákat használjon, amelyek lehetővé teszik a böngésző teljesen működőképes és natív megjelenítését. Androidhoz a [Chrome Custom Tabs](https://developer.chrome.com/docs/android/custom-tabs/), iOS-hez az [SFSafariViewController-t](https://developer.apple.com/documentation/safariservices/sfsafariviewcontroller) ajánljuk.

## Fizetések hitelesítése

A kártyás fizetést a payment gatewayen 3-D Secure használatával kell hitelesíteni. Miután átirányította az ügyfelet a payment gateway / fizetőoldal felé, a payment gateway maga gondoskodik a teljes 3-D S2 hitelesítési folyamatról. Javasoljuk, a lehető legtöbb [fizetési adat](Purchase-metadata) megadását, így növelve annak valószínűségét, hogy a fizetést a kártyakibocsátó hitelesíti [frictionless hitelesítés](Fizetés-hitelesítése#auth-frictionless) és nem kér megerősítést a kártyabirtokos részéről.

Az [Apple Pay](Apple-Pay) fizetés ellenőrzése Touch ID, Face ID vagy Apple Watch segítségével történik.

A [Google Pay](Google-Pay) szintén a Touch ID vagy az Face ID segítségével authenticálható. A Google-fiókban (nem Android-tárcában) tárolt kártya használata esetén a fizetés további ellenőrzésre kerül a 3D Secure segítségével.

## A fizetési idő hosszának megválasztása

Alapértelmezés szerint az ügyfélnek 30 perc áll rendelkezésére a fizetés befejezésére a payment gatewayen / fizetőoldalon. Ha olyan időérzékeny alkalmazással rendelkezik (pl. foglalási rendszer), amely gyorsabb fizetést igényel, akkor a payment gatewayen / fizetőoldalon történő fizetés létrehozásakor lerövidítheti a fizetésre rendelkezésre álló időt a [`payment/init`](Basic-Methods#payment-init-operation) funkció paramétere.

## Várakozás az ügyfél visszairányítására és a fizetés állapotának ellenőrzése

Miután az ügyfelet átirányította a payment gatewayre /fizetőoldalra, a [`payment/status`](Basic-Methods#payment-status-operation) funkcióval folyamatosan ellenőrizheti a fizetés állapotát. Sajnos néha előfordul, hogy az ügyfelet nem irányítják vissza a webáruházba, annak ellenére, hogy a fizetés sikeresen megtörtént és a megrendelés kifizetésre került. Ezért javasoljuk, hogy a payment gatewayre /fizetőoldalra történő átirányítás után harminc perccel (vagy ennél rövidebb idő elteltével, ha a megengedett fizetési időt alacsonyabb értékre állította be) mindig ellenőrizze a fizetés állapotát. A fizetés végleges állapotát (kifizetve / elutasítva) az ügyfélnek a webáruházba való visszatérésétől függetlenül megtudhatja.