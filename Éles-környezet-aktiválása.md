Az integrációs környezetből az éles rendszerre történő átálláshoz az elfogadóhelynek az alábbi teszt forgatókönyveket kell elvégeznie.

⚠️ Ha szeretné megtudni, hogyan kell tesztelni a fejlesztés során, integrációs környezetben, kérjük, látogasson el a [következő](Teszt-kártyák-és-hitelesítési-adatok) webhelyre. Ezek a kártyák nem használhatók éles környezetben.

A következő teszteket az integrációs környezetben (`https://api.sandbox.khpos.hu`) szükséges elvégezni. Ezek a tesztek csak annyiban különböznek a fejlesztés során elvégzett tesztektől, hogy konkrét megadott kártyaszámokat használnak a teszthez.

## Kommunikációs teszt - echo (GET)

1. Indítsa el az [`echo`](Basic-Methods#echo-operation) műveletet a `GET` módszerrel.
1. Ellenőrizze a válaszkódot (200 OK).
1. Ellenőrizze a válasz aláírását (az integrációs környezet kulcsának használatával).
1. A visszaküldött JSON válaszban ellenőrizze a `resultCode` (0) értéket.

## Kommunikációs teszt - echo (POST)

1. hívja meg a [`echo`](Basic-Methods#echo-operation) műveletet a `POST` módszerrel.
1. Ellenőrizze a válaszkódot (200 OK).
1. Ellenőrizze a válasz aláírását (az integrációs környezet kulcsának használatával).
1. A visszaküldött JSON válaszban ellenőrizze a `resultCode` (0) értéket.

## Sikeresen engedélyezett fizetés

1. Végezze el a fizetés inicializálását ([`payment/init`](Basic-Methods#payment-init-operation)) és az azt követő átirányítást a fizetőoldal felé ([`payment/process`](Basic-Methods#payment-process-operation)).
1. Használja a 4000007000010006 számú tesztkártyát, bármilyen érvényes lejárati dátummal és 100-as értékű CVC-vel. Indítsa el a fizetést. Ez a lépés sikeres fizetési hitelesítést és engedélyezést eredményez, és visszairányít a webshopba. Ellenőrizze, hogy a kívánt oldalra került-e vissza a webshopban. 
1. Ellenőrizze a válaszkódot (200 OK).
1. Ellenőrizze a válasz aláírását (az integrációs környezet kulcsának használatával).
1. A visszaküldött JSON válaszban ellenőrizze a `resultCode` (0),`paymentStatus` értékeket (4 vagy 7, a tranzakció `closePayment` beállításaitól függően).

## Fizetés nélküli visszatérés a kereskedői oldalra (ügyfél által törölt fizetés)

1. Végezze el a fizetés inicializálását ([`payment/init`](Basic-Methods#payment-init-operation)) és az azt követő átirányítást a fizetőoldal felé ([`payment/process`](Basic-Methods#payment-process-operation)).
1. Kattintson a "Fizetés törlése és visszatérés a shopba" gombra. 
1. Ellenőrizze a válaszkódot (200 OK).
1. Ellenőrizze a válasz aláírását (az integrációs környezet kulcsának használatával).
1. A visszaküldött JSON válaszban ellenőrizze a `resultCode` (0), `paymentStatus` (3) értékeket.

## Lejárt fizetés (időkorlát)

1. Végezze el a fizetés inicializálását ([`payment/init`](Basic-Methods#payment-init-operation)) és az azt követő átirányítást a fizetőoldal felé ([`payment/process`](Basic-Methods#payment-process-operation)).
1. NE adjon meg semmilyen kártyaadatot, NE küldje el a fizetést, és várjon 30 percet az automatikus visszairányításra a webshopba. Alternatívaként bezárhatja az ablakot, és 30 vagy több perc elteltével hívja a [`payment/status`](Basic-Methods#payment-status-operation)
1. Ellenőrizze a válaszkódot (200 OK).
1. Ellenőrizze a válasz aláírását (az integrációs környezet kulcsának használatával).
1. A visszaküldött JSON válaszban ellenőrizze a `resultCode` (130), `paymentStatus` (6) értékeket.

## Fizetés sztornózása 

1. Végezze el a fizetés inicializálását ([`payment/init`](Basic-Methods#payment-init-operation)) és az azt követő átirányítást a fizetőoldal felé ([`payment/process`](Basic-Methods#payment-process-operation)).
1. Használja a 4000007000010006 számú tesztkártyát, bármilyen érvényes lejárati dátummal és 100-as értékű CVC-vel. Indítsa el a fizetést, amelyet a rendszer engedélyez, majd visszairányítja a shopba.
1. Ellenőrizze a válaszkódot (200 OK).
1. Ellenőrizze a válasz aláírását (az integrációs környezet kulcsának használatával).
1. A visszaküldött JSON válaszban ellenőrizze a `resultCode` (0), `paymentStatus` (4 vagy 7, a tranzakció `closePayment` beállításaitól függően).
1. Hajtsa végre a [`payment/reverse`](Basic-Methods#payment-reverse-operation) műveletet az adott tranzakcióra, amelyet az imént végzett.
1. Ellenőrizze a válaszkódot (200 OK).
1. Ellenőrizze a válasz aláírását (az integrációs környezet kulcsának használatával).
1. A visszaküldött JSON válaszban ellenőrizze a `resultCode` (0), `paymentStatus` (5) értékeket.

## Tesztesetek végrehajtása és integrációs teszt kérése

Amint befejezte az összes forgatókönyv tesztelését vagy kérdése van, kérjük, írjon a vpos_khpos@kh.hu címre. Ezt követően a Pénzforgalmi szolgáltató is teszteli az Ön webshopját és Payment gateway / vpos integrációt. 

## Az éles környezet aktiválása

A tesztek sikeres befejezésének ellenőrzése után tájékoztatjuk Önt az éles környezet aktiválásáról. Ettől a ponttól kezdve tényleges fizetéseket végezhet és pénzösszegeket fogadhat az ügyfelektől. Ne felejtse el elvégezni a következő lépéseket: 

- Ne felejtse el átkonfigurálni a fizetőoldal behívását az integrációs környezetről (`https://api.sandbox.khpos.hu`) az éles fizetőoldalra (`https://api.khpos.hu`). 
- ellenőrizze, hogy a kereskedő privát kulcsa (amelyet a kérések aláírásához használnak) be van-e állítva az éles környezetben. 
- ellenőrizze, hogy a fizetőoldal [nyilvános kulcsa](https://github.com/khpos/Payment-gateway_HU/tree/master/keys) (a válasz aláírásának ellenőrzéséhez használt) konfigurálva van-e az éles környezetben. 
- amennyiben a kereskedő applepay@shopot használ, az Apple Pay éles konfigurációját kell használni (pl. kereskedőID, Apple Pay tanúsítvány stb., lásd az [Apple Pay](https://github.com/khpos/Payment-gateway_HU/wiki/Apple-Pay) fizetési mód leírását) 
- a googlepay@shop kereskedő általi használata esetén a Google Pay éles konfigurációt kell használni (lásd a [Google Pay](https://github.com/khpos/Payment-gateway_HU/wiki/Google-Pay) fizetési mód leírását) 

## Az éles környezet tesztje

A fizetések ügyfelek számára történő lehetővé tétele előtt javasoljuk az éles környezet tesztelését is. Ehhez bármilyen működő hitelkártyát használhat, amelyet általában használ. Ezt a teszt tranzakciót természetesen utólag visszaküldheti. A fizetőoldalra történő át- és visszairányítást mindenképpen javasoljuk kipróbálni, még ha fizetés nem is történik.