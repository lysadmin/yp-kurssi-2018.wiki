# Shell-skriptaus

No nyt! Kaikki aiemmat valinnat elämässäsi ovat johtaneet sinut tähän hetkeen. Tehtävät eivät ole vaikeita, ja ohjaajilta saa apua.

### Materiaalia

`man komento` (joskus `help komento`), lisämatskua `info komento`.

- Komentoreferenssi: http://www.pixelbeat.org/cmdline.html
- Shell-skriptauskurssi: http://www.dartmouth.edu/~rc/classes/ksh/
- UNIX tutorial for beginners: http://www.ee.surrey.ac.uk/Teaching/Unix/
- Tutorial ja hyödyllistä tietoa: https://www.shellscript.sh/

### Ohjeita

Script==skripti==shell-skripti==komentojono==komento==ohjelma==suoritettava tiedosto.

Kaikki tehtävät tehdään päätteessä (komentorivillä), mutta voit toki muokata tuotettavia tiedostoja haluamassasi tekstieditorissa. Ne ovat kaikki ihan tavallisia tekstitiedostoja.

Kaikille skripteille (suoritettaville tiedostoille) tarvitsee suoritusoikeudet (`chmod +x`). Skriptit suoritetaan komentamalla samassa hakemistossa (kuin skriptitiedosto on):

`./skriptitiedosto [parametrit]`

Tehtävän [bash-scripts] jälkeen (~/scripts -hakemistoon laittamiesi) skriptien pitäisi toimia kaikissa hakemistoissa, komentamalla `skriptin_nimi [parametrit]`.

### Esimerkkitehtävä & kolme ratkaisua

Tee komento *file-size*, joka tulostaa parametriksi annettujen tiedostojen yhteiskoon (tavuina). Esim: `./file-size file-size` palauttaa itse file-size-skriptin tiedostokoon. `./file-size *` palauttaa kaikkien hakemistossa olevien tiedostojen tiedostokokojen summan. Mikä lasketaan hakemistojen kooksi?

```bash
# Vaihtoehto 1: for+wc+awk (laskee hakemistojen kooksi 0)

for f in "$@"; do

   s=$(wc -c "$f" 2> /dev/null | awk '{ print $1 }')

   sum=$((sum+s))

done

echo for+wc+awk: $sum

# Vaihtoehto 2: ls+awk+bc (laskee hakemistojen kooksi niiden inoden tms. koon)

echo -n "ls+awk+bc: "

(ls -ld "$@" | awk 'ORS="+" { print $5 }' ; echo 0) | bc

# Vaihtoehto 3: du+tail+cut (laskee hakemistojen koon rekursiivisesti sisällön mukaan)

echo -n "du+tail+cut: "

du -bc "$@" | tail -1 | cut -f 1
```

Voit kokeilla esimerkkiä tallentamalla yllä olevat sisennetyt 14 riviä (#-kommentteineen) kotihakemistoosi tiedostoksi file-size, antamalla sille suoritusoikeuden (`chmod +x file-size`) ja komentamalla päätteessä `./file-size file-size` tai `./file-size *` (suoritus kestää hetken).

*Itse tehtävät ovat helpompia kuin tämä esimerkkitehtävä oli!*

# 1 [bash-kaiku]

Tee shell-skripti kaiku, joka tulostaa ruudulle kaikki sille annetut parametrit. Näin:

```
tunnus@kone:~$ ./kaiku tänään menee just hyvin

tänään menee just hyvin
```
Tallenna kotihakemistoosi nimellä kaiku, anna tiedostolle suoritusoikeus ja kokeile.

HUOM: parametrien määrä voi olla mikä vaan, pitää toimia monella tai vähällä.

Ohje parametrien lukemiseen löytyy [täältä](http://www.dartmouth.edu/~rc/classes/ksh/arguments.html)

# 2 [bash-scripts]

Luo kotihakemistoosi hakemisto scripts ja siirrä kaiku-skripti (tiedosto) sinne.

Lisää scripts-hakemisto [pathiin](http://en.wikipedia.org/wiki/PATH_(variable)). Eli: lisää kotihakemistosi .bashrc -tiedostoon seuraava rivi:

`export PATH=$PATH:~/scripts`

Sulje nykyinen pääte ja avaa uusi. Jatkossa teet kaikki skriptisi scripts-hakemistoon, jolloin ne toimivat päätteessä aina (kaikissa hakemistoissa) ja ilman `./` alkua. Kokeile:

```
tunnus@kone:~$ kaiku menee vaan yhä paremmin\!

menee vaan yhä paremmin!
```

# 3 [bash-wget-images]

Tee shell-skripti wget-images, joka komennolla [wget](http://en.wikipedia.org/wiki/Wget) hakee antamastasi www-osoitteesta kaikki kuvat (eli ainakin jpg- ja png-tiedostot) nykyiseen hakemistoon.

Tallenna edellisessä tehtävässä luomaasi scripts-hakemistoon nimellä wget-images ja anna suoritusoikeus.

Kokeile skriptin toimintaa vaikka kahden kuvan [kevätlumigallerialla](http://www.cs.helsinki.fi/u/skaipiai/kev%C3%A4tlumi/). Komenna:

`wget-images www.cs.helsinki.fi/u/skaipiai/kevätlumi/`

Nykyiseen hakemistoon pitäisi tulla tiedostot etu.jpg ja sivu.jpg, muttei muita (paitsi enintään robots.txt) eikä varsinkaan yhtään alihakemistoa.

Ps. siinä vaiheessa kun skriptisi alkaa hakea loputtomasti tiedostoja mun internetistä, voit tappaa sen perinteisellä näppäinyhdistelmällä <kbd>ctrl</kbd> + <kbd>c</kbd>. Tässä vaiheessa skriptistä puuttuu todennäköisesti enää parametri, joka estää siirtymästä emohakemistoon (parent).

> Näistä kahdesta ensimmäisestä shell-skriptistä olisi yhtä hyvin voinut tehdä aliaksen, koska 1) ne ovat lyhyitä (yhden rivin pituisia) ja 2) niiden muuttujat (käyttäjän/sinun antamat parametrit esim. $@) tulee komennon loppuun. Sen sijaan seuraavassa tehtävässä muuttujat tulevat komentojen ja parametrien väliin (vieläpä kahteen kertaan), jolloin alias ei enää käy.

# 4 [bash-manpdf]

Tee skripti manpdf, joka tekee annetusta mistä tahansa man-sivusta pdf-tiedoston. Esim. "man bash" → bash.pdf:

`man -t bash | ps2pdf - bash.pdf`

Tallenna scripts-hakemistoon, anna suoritusoikeus ja testaa esimerkiksi komennolla `manpdf cat`.

# 5 [bash-thumb]

Tee kuvankäsittelyskripti thumb, joka tekee parametriksi annetuista kuvatiedostoista eri-kuvakokoiset versiot [ImageMagickin](http://www.imagemagick.org/) [convert](http://www.imagemagick.org/script/convert.php)-komennolla.

**OBS. Tämä on huomattavasti haastavampi kuin aiemmat skriptit.**

Lopullisen thumb-komennon esimerkkisuoritus (hakemistossa, johon hait kuvia tekemälläsi wget-images -skriptillä):

```
$ ls
etu.jpg  sivu.jpg

$ thumb 600x *.jpg

$ ls -l
-rw-r--r--   1 samuli  staff  462321  4 Tou 10:17 etu.jpg
-rw-r--r--   1 samuli  staff  409224  4 Tou 10:25 sivu.jpg
-rw-r--r--   1 samuli  staff  147815  2 Lok 23:23 etu-600x.jpg
-rw-r--r--   1 samuli  staff  117912  2 Lok 23:23 sivu-600x.jpg

$ identify *.jpg
etu.jpg JPEG 1200x800 1200x800+0+0 8-bit DirectClass 451KiB …
sivu.jpg JPEG 1200x800 1200x800+0+0 8-bit DirectClass 400KiB …
etu-600x.jpg JPEG 600x400 600x400+0+0 8-bit DirectClass 143KiB …
sivu-600x.jpg JPEG 600x400 600x400+0+0 8-bit DirectClass 115KiB ...
```

Ei hätää, ImageMagick hoitaa kaiken puolestasi, sinun tarvitsee vain käsitellä tiedostonimiä!

Skripti ON PARASTA tehdä osissa. Ensimmäinen versio osaa vain yhden tiedoston kerrallaan, toinen versio monta, kolmas versio siirtää "600x" tms merkinnän tiedostonimen loppuun niin että aakkosjärjestys säilyy oikeana, neljäs versio tallentaa uudet kuvatiedostot aina nykyiseen hakemistoon, ei siihen jossa alkuperäiset kuvatiedostot ovat (ImageMagickin oletus).

**Skriptin on toteutettava vähintään kaksi (2) näistä neljästä (4) ominaisuudesta.** Ominaisuudet voi toteuttaa myös muussa järjestyksessä kuin alla ehdotetussa.

- thumb 300x megatron.jpg → 300x-megatron.jpg
- thumb 300x *.jpg → {300x-megaman.jpg, 300x-megatron.jpg}
- thumb 300x *.jpg → {megaman-300x.jpg, megatron-300x.jpg}
- thumb 300x orig/*.jpg → {./megaman-300x.jpg, ./megatron-300x.jpg}

Vinkkejä ja valmiita vastauksia.

- Jos omalla koneellasi ei ole convert-komentoa, asenna ImageMagick: `sudo apt-get install imagemagick`.
- Komento shift siirtää komentoriviparametreja vasemmalle: $1 katoaa, $2→$1, $3→$2, … ja edelleen $@ koostuu kaikista parametreista paitsi alkuperäisestä $1.
- Convert ei osaa kovin ihmisystävällisesti käsitellä useita lähde- ja kohdetiedostoja yhtä aikaa, joten kannattaa tehdä oma for-looppi, jossa prosessoit kuvat yksittäin.
- Seuraavista on hyötyä, kun rakennat kohdetiedoston nimeä:

    ```
    ext=${f##*.}
    base=$(basename $f .$ext)
    dir=$(dirname $f)
    ```
- Kokeile, mitä muuttujat sisältävät. Lisää thumb-skriptiisi rivi:

    `echo dir=$dir, base=$base, ext=$ext`

    ja käynnistä skripti parametrinaan jokin (eri hakemistossa oleva) kuvatiedosto.

Kaipaatko lisää? Nämä tehtävät oli kopioitu Helsingin yliopiston Tietojenkäsittelytieteen laitoksen Tietokone työvälineenä -kurssin materiaalista. Sieltä löytyy [kaikenlaisia tämän kurssin aihealueita käsitteleviä tehtäviä](https://github.com/HY-TKTL/lapio-2017/wiki). Tehdään niistä vielä lisää meille sopiviksi mukautettuja versioita seuraaville oppitunneille.