# CLAUDE.md

Julkinen: SmartShunt/SmartSolar/laturi BLE:n yli ilman VE.Direct-kaapeleita.

Tarkempi kuvaus: README.md. Koko järjestelmän yleiskuva ja aloitusohje: ONBOARDING.md
(repossa venus-os-home-server).

## Säännöt (koko venus-os-projekti)
- Vastaa suomeksi, koodi, kommentit ja README englanniksi.
- Ei commitointia, pushausta, tägiä tai releasea ilman käyttäjän lupaa. Työ omassa haarassa
  ja pull request; main-haaraan ei pushata suoraan.
- Ei oikeaa sijaintia reposeihin. Testeissä ja esimerkeissä käytetään keksittyä 59.8752 N 24.6375 E.
  Tarkista ennen pushausta: grep koordinaateille.
- Ei salaisuuksia reposeihin (tokenit, salasanat, VRM-/Telegram-avaimet, BLE-avaimet, IP:t).
  Ne ovat salasanamanagerissa.
- Venus OS:n juuri on vain luku. Asennukset ovat /data/-alla ja säilyvät firmware-päivityksissä.
- Pi:lle (veneen laite) ei deployata eikä ajeta mitään ilman Mikon lupaa. Kehitys ja testit paikallisesti.
- Dokumentaatio kuvaa nykytilan: ei vanhoja vaihtoehtoja tai korvattuja laitteita.
