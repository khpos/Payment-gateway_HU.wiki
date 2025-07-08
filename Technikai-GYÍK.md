## Az eAPI hívásakor mindig 401 (Nem engedélyezett) HTTP-állapotot kapok

Ezt az esetek többségében a helytelen aláírás okozza. A leggyakoribb hibák:

- helytelen az aláírás kiszámításához használt karakterlánc, vagy hibás az aláírást kiszámoló algoritmus. További részletekért olvassa el az [integrációt és az API biztonságát](Request-Signing-and-Response-Signature-Validation) ismertető szakaszt.
- helytelen titkos kulcsot használtak a kérés aláírásához (pl. Összekeveredtek az integrációs és az éles környezetben használt kulcsok).
- `payment/init` művelet során (pontosabban a `closePayment` paraméterben) nem használható az alapesetben engedélyezett `true`, illetve `false` érték – helyettük (php esetén) `1`, illetve `0` használandó.

## Milyen algoritmusra van szükség az aláírás létrehozásához és ellenőrzéséhez?

Az aláírás létrehozásához és ellenőrzéséhez SHA-256 alapú algoritmust kell használni. Például Java-ban használja a „SHA256withRSA” algoritmust a `java.security.Signature` osztály inicializálásához, PHP-ban pedig az „OPENSSL_ALGO_SHA256” algoritmust az `openssl_sign()` és az `openssl_verify()` funkcióhoz.

[Példa Java-ban megvalósított titkosítási műveletre](https://github.com/khpos/Payment-gateway_EN/blob/main/examples/eApi%20v1.0/java/eAPI-v10-hu-connector/src/main/java/cz/monetplus/mips/eapi/v10hu/service/CryptoServiceImpl.java)

[Példa .NET keretrendszerben megvalósított titkosítási műveletre](https://github.com/khpos/Payment-gateway_EN/blob/main/examples/eApi%20v1.0/dotNET/KHGTWDemo/KHGatewayClientExample/Security/Crypto.cs)

## Hány tétel adható hozzá a kosárhoz?

Az v1.0 eAPI használatakor minimum egy tételt (pl. „egyenlegfeltöltés”) hozzá kell adni a kosárhoz, és a hozzáadott tételek száma maximum kettő lehet (pl. „mobiltelefon” és „szállítási költségek”). A későbbi verziók be fognak vezetni egy többféle lehetőséget kínáló új kosarat. 

## A payment/init művelet meghívásakor 900-as válaszkódot kapok

Ügyeljen arra, hogy a kosárban lévő tételek helyes formátumban legyenek megadva. A fizetőoldal egy listát vár a `cart` (kosár) paraméterhez rendelt tételekről, vagyis a tételeket abban az esetben is `[` és `]` közé kell tenni, ha csak egyetlen tétel van a kosárban.

Helyes formátum: 

```
"cart":[ { "name":"Reservation", "quantity":1, "amount":10000 } ]
```

Helytelen formátum: 

```
"cart": { "name":"Reservation", "quantity":1, "amount":10000 }
```

## Hogyan kell betölteni a PEM-formátumú nyilvános kulcsot?

A fizetőoldal nyilvános kulcsa szöveges PEM-formátumban kerül kiosztásra. Az inicializálást a következő példakódokkal végezheti el:

### JAVA

```
String publicKeyFileName = "test.pub";
String content = FileUtils.readFileToString(new File(publicKeyFileName));
content = StringUtils.remove(content, "-----BEGIN PUBLIC KEY-----");
content = StringUtils.remove(content, "-----END PUBLIC KEY-----");
X509EncodedKeySpec keySpec = new X509EncodedKeySpec(Base64.decodeBase64(content));
KeyFactory keyFactory = KeyFactory.getInstance("RSA");
PublicKey publicKey = keyFactory.generatePublic(keySpec);
```

### PHP

```
$publicKeyFileName = "test.pub";
$fp = fopen ($publicKeyFileName, "r" );
if (! $fp) {
    throw new Exception ( "Public key " . $publicKeyFileName . " not found" );
}
$content = fread ($fp, filesize ( $publicKeyFileName ) );
fclose ( $fp );
$publicKey = openssl_get_publickey ( $content );
```

### .NET

Example of sign() and verify() operations [in this snippet](https://github.com/khpos/Payment-gateway_EN/blob/main/examples/eApi%20v1.0/dotNET/KHGTWDemo/KHGatewayClientExample/Security/Crypto.cs).

## A fizetés/feldolgozás hívás „404 Nem található” HTTP-állapottal tér vissza

A [`payment/process`](Basic-Methods#payment-process-operation) művelet meghívása a `GET` metódussal történik. Ügyeljen arra, hogy az URL-cím utolsó része – a `signature` (aláírás) paraméter – ez legyen: „URL encoded”. A fizetőoldalnak küldött aláírás base64 kódolású formában kerül továbbításra, ezért `/` karaktert is tartalmazhat. A fizetőoldal nem fogad el helytelenül formázott kérést (mivel nem tudja betölteni az `aláírás` értékét).

## Milyen időzónát használjak a dttm paraméterben?

Használja a [`CET/CEST` időzónát](API-Integration#dttm-validation). A fizetőoldal által küldött válaszok is ugyanezeket a beállításokat használják. Ennek az a fő előnye a kereskedő számára, hogy leegyszerűsíti az elküldött kérések nyomon követését. A paraméter elsősorban az aláírások kiszámításához használatos.

## Milyen kódolás alkalmazandó a JSON kérésekben?

Az eAPI hívásokban szereplő JSON kérésekben UTF-8 kódolást kell használni.

## SSL hiba miatt sikertelen a fizetés konfigurálása

Lehetséges, hogy nem támogatott/régi OpenSSL verziót, esetleg SSL v2/v3, TLS v1.0, illetve TLS v1.1 titkosítási protokollt használ. Ha a rendszer SSL hibát jelez, javasoljuk, hogy frissítsen egy TLS v1.2 protokollt támogató OpenSSL verzióra.

```
reason: error:14077410:SSL routines:SSL23 _GET_SERVER_HELLO:sslv3 alert handshake failure
```

## A fizetés konfigurálása sikertelen egy, az API-val folytatott kommunikációban használt nem megbízható tanúsítvány miatt.

A kereskedő kiszolgálója – az a rendszer, amelyen a kereskedő webáruháza fut – a következő URL-címen keresztül kommunikál az eAPI-val: `https://api.khpos.hu`. Ezt a webhelyet HTTPS protokoll védi. Az integrációhoz a kereskedőnek mindössze a fizetőoldal címét kell megadnia a webáruház oldalon, azonban az alkalmazott technológiától függően (például Java használata esetén), további konfigurálás is szükséges, ami a `https://api.khpos.hu` részére kiadott tanúsítványok úgynevezett *truststore* fájlhoz adásával végezhető el. A webáruház oldalon ez biztosítja, hogy a `https://api.khpos.hu` kiszolgálóval létrehozandó biztonságos kapcsolat kiépítése során a webáruház megbízhatónak tekintse a kiszolgálót. Az, hogy a megbízható tanúsítványok hogyan vannak implementálva, a harmadik fél alkalmazásának programozójától függ. Javasoljuk, hogy biztonsági okokból ezt az integrációt használják.
A `https://api.khpos.hu` részére létrehozott tanúsítványok csak korlátozott időre szólnak. A tanúsítványok érvényességét és cseréjét a következő, _Tanúsítványcsere_ című szakasz ismerteti.

Amennyiben kapcsolódási probléma merülne fel a `https://api.khpos.hu` kiszolgálóval, le kell tölteni egy új tanúsítványt a [https://api.khpos.hu](https://api.khpos.hu/api) webhelyről az új tanúsítvány aláírásához használt összes CA tanúsítvánnyal együtt. Ezt a CA tanúsítványokat is tartalmazó új tanúsítványt azután hozzá kell adni a truststore fájlhoz (például Java).
 
A tanúsítvány vagy tanúsítványok truststore fájlhoz adására vonatkozó követelményt a kereskedő webáruházát futtató rendszerek konkrét konfigurációja határozza meg. Előfordulhat, hogy a kereskedő webáruházát futtató rendszer – Java technológia alkalmazása esetén – azt az alapértelmezett *cacerts* fájlt használja erre a célra, amelyben a Java csomag telepítése során a gyökértanúsítványokat eltárolta. Ebben az esetben elképzelhető, hogy semmilyen módosításra nincs szükség (a `https://api.khpos.hu` új tanúsítványa már alá van írva a hitelesítésszolgáltató tanúsítványa segítségével, amelyet a *cacerts* fájlban korábban elmentett gyökértanúsítvánnyal írtak alá. A `https://api.khpos.hu` részére kiadott eredeti és új tanúsítvány esetében is ugyanaz lesz a gyökértanúsítvány). Mindehhez azonban szükséges, hogy frissített JAVA csomag legyen telepítve, amely tartalmazza az aktuálisan érvényes CA tanúsítványokat.

### Tanúsítványcsere [https://api.khpos.hu](https://api.khpos.hu/api)

Ez azon ügyfelek számára fontos, akik beállították a megbízható tanúsítványok ellenőrzését a [https://api.khpos.hu](https://api.khpos.hu/api) webhelyen.

A kiszolgáló tanúsítványának érvényessége 2025. április 15-án, hétfőn lejár. Egy hónappal e dátum előtt közzétesszük a kiszolgálótanúsítvány cseréjének határidejét. Felhívjuk a figyelmét, hogy az új tanúsítványokkal együtt az összes felső szintű CA tanúsítvány is cserére kerül.

Az aktuálisan érvényes tanúsítvány megtalálható a [https://api.khpos.hu](https://api.khpos.hu/api) webhelyen.

## A generált kulcsot nem lehet letölteni Safari böngészővel

A Safari régebbi verziói nem töltik le automatikusan a [kulcsgeneráló alkalmazás](https://pay.khpos.hu/keygen/) segítségével létrehozott kulcsokat, és a kulcs csak a böngészőben jelenik meg. Amennyiben nem tudja a Safarit újabb verzióra frissíteni, javasoljuk, hogy manuálisan tárolja a kulcsot a ⌘+S billentyűkombináció segítségével.

## A 3DS SDK hibát ad a 1310-es hibakóddal és a "Sikertelen tanúsítványlánc ellenőrzése az acsSignedContentből" hibaüzenetet a sandbox környezetben

A 3DS SDK használatával végzett hitelesítés sikeres teszteléséhez a sandbox (integrációs) környezetben a következő teszt Monet+ CA tanúsítványt kell konfigurálni a 3DS SDK-n belül. Ezt a tanúsítványt a sandbox környezetben a „kibocsátó” szimulátor oldalán használják, ugyanazt a tanúsítványt (VISA és MasterCard kártyákhoz is) kell használni a 3DS SDK-n belül. A tanúsítvány a kicserélt adatok védelmére szolgál.

```
MIIDRTCCAi2gAwIBAgIJAJLLxUToqEONMA0GCSqGSIb3DQEBBQUAMDkxCzAJBgNVBAMMAmNhMQ4wDAY
DVQQKDAVNb25ldDENMAsGA1UEBwwEWmxpbjELMAkGA1UECAwCQ1owHhcNMTkwNTAyMTA1MDI4WhcNMz
kwNDI3MTA1MDI4WjA5MQswCQYDVQQDDAJjYTEOMAwGA1UECgwFTW9uZXQxDTALBgNVBAcMBFpsaW4xC
zAJBgNVBAgMAkNaMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApdbbhP/jFppHzJlvwAfs
3OJwf6aE4KHtQNX9OxZQEYU9oIaka1skt6cDdYPgnBq0V/NZyT6QhELQH0Jz1ODO7k54uDfHPKVa6q2
SCMHgtWzS1MnATTIs4Tk1MZmaUffcq0i8FZCkDUaTMvw3zjNXKNK63CTmzbZn780X5DsrOLe7PZhjY0
Oh3/xHmkPJxv6VyrQZrwS7sLVnHRNehubpcdRbSjTQ6vKvJijHFVLWWOaMCNF1mCpNNlx2ryhI2B28/
hjUoiWZOkuXENe2Zd6uGiyq4L3G6u5xQtb3agKYScly/Wsf4Um6WX/Fxq9rjvGFiuF8Taoat3UsC2WI
RiweswIDAQABo1AwTjAdBgNVHQ4EFgQUetOWxknkAOSnbLkRKuaCrEnTEAMwHwYDVR0jBBgwFoAUetO
WxknkAOSnbLkRKuaCrEnTEAMwDAYDVR0TBAUwAwEB/zANBgkqhkiG9w0BAQUFAAOCAQEAiobsm/gVej
bD+bskg62Gg/X6dqn7TcixKT5EqseyIf32f+sUn2qG5UiK7L31wWzhhY5hvCrgDw0pHdVKNxC0Hm6DC
bnEExHUxXJWZi3F51xj4VHlrn6ZcVbTG79S30fxe4X2XNlXpdIGuTmPY4pl9p7YnB8edDJXpaP5BltJ
xTVhVIjwf7zxFemhW1ADOCg+Rv5SuakQjlR7Q2hKk0d7S/4urcEWRJABf4b4RsWJ/p7KJlBHRYSIX2z
DOKfsBRly5VIJhSgU9+gqztybhmTaBkapilSLSBNR0tTAeDZWlHz4Lbfx0IqF9FE4AukC4Lyqj6n/xg
Nvs8PfBjNaTLluIw==
```

## A készülék ujjlenyomata és annak használata  

Az API-ban az ujjlenyomat struktúrának két előfordulása van, a kereskedőnek a következő módon kell használnia:  

- böngészős fizetés esetén, és ha a kibocsátó a feldolgozáshoz megköveteli az eszköz ujjlenyomatát, az ujjlenyomat-struktúra a _init_ hívás válaszában kerül vissza (az adatok az `actions.fingerprint.browserInit`-ben kerülnek visszaadásra). Alkalmazásalapú fizetés esetén (integrált SDK-val) az ujjlenyomat-struktúra az SDK inicializálása érdekében az _init_ hívás válaszában (`actions.fingerprint.sdkInit`) kerül visszaküldésre.  
- az ujjlenyomat struktúra egy _process_ hívás kérésében kerül elküldésre. További adatokat tartalmaz a fizetési hitelesítéshez (vagy a böngésző paramétereit, vagy a fizetési hitelesítéshez szükséges SDK paramétereket). Ha az `clientInitiated` paraméter true-ra van állítva az `oneclick/init` műveletben, akkor az ujjlenyomat struktúra az `oneclick/process`-ben kötelező. Az `applepay/process` és a `googlepay/process` hívásoknál mindig kötelező. 

Böngészőn keresztül történő fizetés esetén a kártyakibocsátónak kell eldöntenie, hogy szükséges-e böngésző-ujjlenyomat (a kereskedő köteles feldolgozni a böngésző-ujjlenyomatot, ha az _init_)hívás válaszában az `actions.fingerprint.browserInit` visszaküldésre kerül). Bár a kibocsátó nem követeli meg a böngésző ujjlenyomatát, a kereskedőnek a 3DS hitelesítéshez szükséges összes paramétert el kell küldenie a process-hívás kérésében. A kereskedőnek további adatokat kell gyűjtenie a fizetési hitelesítéshez (lásd [dokumentáció](https://github.com/khpos/Payment-gateway_HU/wiki/Methods-for-OneClick-payment#fingerprintbrowser-data-)) az eshop oldalán, az összes paramétert ezután töltse be az `fingerprint.browser` struktúrába, és küldje el egy _process_ hívásban).