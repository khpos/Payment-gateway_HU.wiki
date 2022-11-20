A teszt és az éles környezetben eltérő kulcspárokat kell használni, melyet egy
egyszerű, online applikáción keresztül kell generálni, az alábbi elérhetőségen:

Teszt környezet: https://sandbox.khpos.hu/keygen

Éles környezet:  https://pay.khpos.hu/keygen 

[[img/hu_HU/keygen/01-keygen-login-en.png | height=150px]]


- adja meg a vPOS TID azonosítót (gateway ID) és a szerződésben rögzített technikai e-mail címet
- generálja le a kulcspárt (Generate key)

[[img/hu_HU/keygen/02-keygen-main-page-en.png | height=250px]]

- a privát és publikus kulcsot töltse le (Save private key, Save public key)
- a publikus kulcsot töltse fel a rendszerbe (Submit public key to K&H PS)

**A tesztkörnyezeteben (Sandbox) a feltöltött kulcs azonnal használható!**

Éles környezet esetén a generált kulcspához egy automatikus üzenet érkezik a megadott tech. email címre, amely tartalmaz egy egyszeri aktiváló kódot.
A POS24 alkalmazásban a megadott kóddal **aktiválnia** kell a generált kulcspárt!
(vPOS (Payment gateways) / vPOS terminálok)

[[img/hu_HU/keygen/03-posmerchant-vpos-list-en.png]]

[[img/hu_HU/keygen/04-posmerchant-merchantkey-otp-en.png]]

Sikeres aktiválás esetén az alábbi üzenet jelenik meg, mely után a kulcs azonnal használható az éles környezetben.

[[img/hu_HU/keygen/05-posmerchant-merchantkey-activation.png]]
