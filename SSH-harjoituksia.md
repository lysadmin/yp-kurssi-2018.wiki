# SSH-harjoituksia

Tällä viikolla harjoitellaan etäyhteyden ottamista palvelimelle. Harjoituspalvelimena toimii atk-luokan nurkassa sijaitseva tietokone milou, jolle on luotu harjoittelua tunnukset, joilla kirjautuminen onnistuu.

**Harjoituksia ei siis tehdä mahdollisella lyseon tunnuksella, jos sellaisen omistat, vaan tätä varten jaettu käyttäjätunnus on lapulla jokaisen koneen edessä.**

Muista, että joka komennosta saa ohjeita kirjoittamalla man **komento** esim. man scp

# 1 [ssh-milou]

Ota ssh-yhteys koneelle milou (192.168.1.3)

voit kokeilla: 

ssh **omatunnus**@milou

ja

ssh **omatunnus**@192.168.1.3

molemmat saavat aikaan saman asian.


Kun olet kirjautunut, komentorivillä näkyy:

tunnus@milou:~$

kun haluat kirjautua ulos, kirjoita: logout

tai paina ctrl+d


kun haluat kirjautua ulos, kirjoita 

# 2 [scp]

Siirrä (siis kopioi) tiedosto (tai hakemisto) komentorivitse paikalliselta koneelta palvelimelle. Tämä tehdään komennolla scp.

Komento: `scp lähdetiedosto tunnus@milou:kohdehakemisto` (muista korvata tiedosto, hakemisto ja tunnus omillasi)

Kohdehakemiston voi jättää tyhjäksi, mutta kaksoispiste tarvitaan (se merkkaa scp:lle, että kyseessä on etäpalvelin, ei paikallisen koneen hakemisto). Ks. myös `man scp`, mitä hyödylliset -p ja -r optiot tekevät.

# 3 [scp-2]

Kopioi jokin tiedosto palvelimelta. (Esimerkiksi luo ensin tiedosto ja sitten yritä kopioida se omalle koneelle.) Kaksi esimerkkiä:

`scp tunnus@milou:lähdetiedosto kohdehakemisto`

`scp -pr tunnus@milou:lähdehakemisto kohdehakemisto`

Nyt sekä lähde että kohde on annettava. Nykyiseen hakemistoon voit kopioida antamalla kohdehakemistoksi . (piste).

# 4 [ssh-verkkolevy]

Scp:tä kätevämpää on usein ssh-verkkolevy: miloulla sijaitseva kotihakemistosi näkyy koneella kuin se olisi ulkoinen (hidas) kovalevy!

Todo: ei vissiin toimi :(

# 5 [ssh-avaimet]

Nyt kun olet käyttänyt ssh:ta ja kavereita, alkaa jo ärsyttää salasanan syöttäminen jatkuvasti. Niin ärsyttää muitakin, ja ratkaisu on julkinen+salainen avainpari.

Luo paikallisen tietokoneen *~/.ssh* -hakemistoon julkinen ja salainen avainpari komennolla `ssh-keygen`. Kopioi julkinen avain **milou**-palvelimen hakemistoon ~/.ssh. 

Testaa: `ssh tunnus@milou`.

> Jos ssh kysyy silti salasanaa koita `ssh -i ~/.ssh/id_rsa tunnus@milou` Tämä täsmentää käytettävän avaimen. Vaihda tarvittaessa `~/.ssh/id_rsa` avaimesi polkuun.

# 6 [ssh-x11]

Itse asiassa ssh ei ole pelkästään komentorivi, vaan sen kautta voidaan välittää myös graafinen X11-ympäristö! Toimii suorilta Ubuntussa ja macOS:ssä, kunhan asennat siihen X11:n (macOS:n asennuslevyltä tai uudemman [XQuartzin](http://xquartz.macosforge.org/landing/)). Windowsiin pitää asentaa rankempi [X11-palvelin](http://freedesktop.org/wiki/CygwinX/), tätäkään ei olla testattu.

Komenna: `ssh -Y tunnus@milou`

Kokeile käynnistää mikä tahansa graafinen ohjelma, esim. Chromium-selain komennolla `chromium-browser`.

# 7 [rsync]

Kopioi ohjelmalla [rsync](http://en.wikipedia.org/wiki/Rsync) jokin n. 1–10 megatavun kokoinen tiedosto (esim. digikameran alkuperäinen kuvatiedosto tai yksi mp3-tiedosto) palvelimen kotihakemistoosi.

Kun saat kopioinnin onnistumaan, suorita sama komento uudestaan ja katso onko nopeampi! Rsync ei oletuksena onnistuessaan tulosta mitään näytölle. Siksi alla `--progress`, kokeile myös `-v`.

1. `rsync --progress isohko_tiedosto tunnus@milou:`
2. `rsync --progress isohko_tiedosto tunnus@milou:`

Eli siirrä SAMA tiedosto uudestaan! Kumpi oli nopeampi?

*Rsync on vakiona myös macOS:ssä, Windowsille sen saa helpohkosti [internetistä](http://www.rsync.net/resources/howto/windows_rsync.html).*

> Rsync toimii kuin aiemmin käytetty [scp](http://en.wikipedia.org/wiki/Secure_copy), joka kopioi tiedostoja ssh:n yli. Rsync ei kuitenkaan kopioi, vaan synkronoi: se ei kopioi muuttumattomia tiedostoja uudestaan, ja muuttuneista se kopioi ainoastaan muuttuneet kohdat. Tämä säästää rutkasti aikaa ja internet-kaistaa, ja on varmuuskopiointiin täydellinen (komentorivi)työkalu. Rsync on ihan mielettömän mainio!

# 8 [rsync-hakemisto]

Kopioi rsyncilla hakemisto (esim. ~/Documents) palvelimelle hakemistoon ~/bakup. Hakemiston kopiointi tapahtuu antamalla rsyncille käytännössä aina käytettävä parametri `-a`. Ks. `man rsync` tai [paras löytämäni tutoriaali vuodelta 2004](http://www.enterprisenetworkingplanet.com/netos/article.php/10951_1573881_2/rsync-A-Backup-Strategy-for-Modern-Times.htm).

Tavoite on, että ~/Documents on palvelimella hakemisto ~/bakup/Documents, ei niin että  ~/Documents -hakemiston sisältö on palvelimella hakemistossa ~/bakup!

**Huom.** rsync toimii eri tavoin riippuen, laitatko lähdehakemiston perään kauttamerkin "/". Yleensä et halua laittaa kauttamerkkiä, jolloin kopioidaan koko hakemisto, ei vain sen sisältöä.

Kaipaatko lisää? Nämä tehtävät oli kopioitu Helsingin yliopiston Tietojenkäsittelytieteen laitoksen Tietokone työvälineenä -kurssin materiaalista. Sieltä löytyy [vaikka mitä](https://github.com/HY-TKTL/lapio-2017/wiki).