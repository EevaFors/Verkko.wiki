# TCP/IP-verkon periaate

![Nimetön kaavio](https://github.com/EevaFors/Verkko/assets/156064654/12930d03-2829-46e0-a2ef-722914a84e5a)


Kuvassa on kuvattu koulun verkon ydinpalvelut yhden luokassa olevan koneen kannalta. Kone on Windows 11 - käyttöjärjestelmää käyttävä työasema. Kaaviossa on koneen TCP/IP-asetusten ikkuna ja siihen liittyvät palvelimet, joiden IP-osoitteet on saatu DHCP-palvelimelta.

## DHCP-palvelu
Nykyaikaisissa koti- ja yritysverkoissa työasemat saavat tarvitsemansa asetukset **Dynamic Host Configuration Protocol**-protokollaa (DHCP) käyttävältä palvelimelta. Se antaa työasemille tyypillisesti seuraavat asetukset:

* IP-osoite
* IP-osoitteen verkko- ja koneosan jakava verkkopeite (maski)
* Lähimmän reitittimin IP-osoite eli ns. oletusuhdyskäytävä (Default Gateway)
* Internet-nimipalvelinten (Domain Name Service, DNS) IP-osoitteet

Asetuksissa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, mutta yleensä edellä luetellut riittävät. Nykyisin on käytössä rinnakkain IPv4 ja IPv6 osoitteet. Palvelin voi jakaa molempia tai useimmin ainoastaan IPv4 osoitteita.

### DHCP-palvelun toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille osoitetun **DHCP Discovery**-viestin. Jos verkosta löytyy DHCP-palvelin, se vastaa viestiin **DHCP offer** - viestillä, jossa se tarjoaa koneelle IP-asetuksia. Viestin saatuaan työasema lähettää **DHC Request** - viestin, jolla se tilaa tarjotut asetukset. Lopullisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgement**-viestillä.

Työasema saa asetukset käyttöönsä vain määräajaksi (leasetime), joka vaihtelee tyypillisesti puolesta tunnista useisiin vuorokausiin. Kun puolet määräajasta on kulunut, työasema yrittää uusia saamansa asetukset lähettämällä DHCP Request-viestin. Jos palvelin vastaa siihen DHCP Acknowledgement - viestillä asetusten käyttöä voidaan jatkaa. Jos palvelimen asetuksia on muutettu, se vastaa **DHCP Not Acknowledged** - viestillä. Silloin vanhojen asetusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. Näin tehdään myös jos palvelimelta ei saada mitään viestiä.

## DNS-palvelu
Jokainen organisaatio vastaa omien palvelimiensa nimipalveluista. Yleisin nimipalvelu on Domain Name Service(DNS). Nimipalvelussa käyttäjä tietää palvelimen nimen ja kysyy sitä vastaavaa IP-osoitetta palvelimelta. Jos kysely koskee jonkin toisen organisaation laitetta, kysely välitetään eteenpäin, esim. oman operaattorin nimipalvelimelle (Forwarder DNS), joka taas lähettää sen tarvittaessa eteenpäin.

![3](https://github.com/EevaFors/Verkko/assets/156064654/288dabe9-835e-480a-afc1-a7c89b69c197)

Internetissä tietokoneiden nimet ovat hierarkkisia. Täydellisesti muodostettu nimi (Fully Qualified Domain Name, FQDN) on muotoa kone.organisaatio.verkkotyyppi. Arkisessa käytössä jätetään viimeinen piste pois koneen nimestä. Esim. Rasekon web-palvelimen nimi olisi FQDN-muodossa `www.raseko.fi`. Monet organisaatiot eivät kuitenkaan ylläpidä julkista (internettiin näkyvää) nimipalvelua, vaan ovat ulkoistaneet sen omalle operaattorilleen. Todellisuudessa Rasekon web-palvelinkaan ei ole Rasekon verkossa, vaan web-hotellin palvelimella. Sille on luotu alias. Oikea nimi on `fi-rantala.seravo.com`, jolle on luotu alias, jotta kone löytyy organisaation nimellä. Nykyisin nimien merkitys Internetissä on vähentynyt, koska koneet saavutetaan pääasiassa sakukoneiden, kuten Googlen avulla. Organisaation sisäisessä käytössä nimipalvelinten rooli on edelleen ensiarvoisen tärkeä. Tästä syystä sisäverkossa on yleensä vähintään kaksi DNS-nimipalvelinta.

## WINS-palvelu
Suuremmissa organisaatioissa saattaa olla useita reitittimien erottamia lähiverkkoja, joissa käytetään **NETBIOS** - nimiä. Ne ovat ei-hierarkisia konenimiä. Tyypillinen esimerkki voisi olla SQL Server - tietokantapalvelimen instanssinimi `\\SERVER1\SQLEXPRESS`. Nimiä vastaavia IP-osoitteita voi tallentaa **Windows Internet Name Services** - palvelimelle. Jos sellainen on käytössä DHCP-palvelin kertoo osoitteen työasemille.

## Reititys
Koneen paikallisessa lähiverkossa käymä liikenne perustuu osoitteisiin eli ns. MAC-osoitteisiin (Media Acces Control). Kun työasema haluaa muodostaa yhteyden palvelimeen, selvitetään ensin mitä IP-osoitetta palvelin käyttää. Yleensä tieto saadaan DNS-palvelimelta. Seuraavaksi selvitetään kuuluvatko työasema ja palvelin samaan lähiverkkoon. Se tehdään vertaamalla omaa IP-osoitetta ja maskia palvelimen IP-osoitteeseen. Jos verkko-osat molemmissa osoitteissa ovat samat, molemmat koneet kuuluvat samaan lähiverkkoon ja ne voivat keskustella suoraan keskenään.

Esim. halutaan muodostaa yhteys tietokantapalvelimeen `sql11.starasoft.intra`;

1. Katsotaan omista IP-asetuksista DNS-palvelimen IP-osoite ja kysytään siltä palvelimen IP-osoitetta
2. DNS-palvelin vastaa, että tietokantapalvelin löytyy IP-osoitteesta `192.168.253.10`
3. Saatua osoitetta verrataan omaan osoitteeseen `192.168.253.50/24`. Siinä 24 ensimmäistä hittiä kuuluu osoitteen verkko-osaan, jolloin verkoksi tulee `192.168.253.0`eli kolme ensimmäistä pisteiden erottamaa **oktettia** muodostavat verkko-osan, viimeisen oktetin jäädessä koneen osoitteeksi ko. verkon sisällä. Jos oma maski (24) yhdistetään palvelimen osoitteeseen, sillä on sama verkko-osa. Tästä päätellään, että molemmat koneet sijaitsevat samassa lähiverkossa (Local Area Network, LAN). 
4. Koska koneet ovat samassa verkossa pitää selvittää palvelimen MAC-osoite. Se saadaan selville **Address Resolution Protocol**:n avulla lähettämällä 
ns. ARP-kysely kaikille lähiverkon koneille "192.168.196.10 kerro MAC-osoitteesi". Kone jolla on tuo osoite, vastaa ja kertoo oman MAC-osoitteensa tyyliin "192.168.196.10 on A0-00-5D-36-FF-D2"
5. Työasema tallentaa tämän tiedon omaan ARP-välimuistiinsa (Windows-koneessa 4min. ajaksi).
6. Työasema lähettää viestin tähän osoitteeseen, jonka lähiverkon kytkin välittää oikeaan kaapeliin.

### Oktetti ja maskit
Okteteilla tarkoitetaan 8 bitin muodostamaa kuviota (bit pattern). Kyseessä on binäärimuotoinen esitys, mutta koska luvuista tulee pitkiä, käytetään lyhyempiä muotoja eli kymmenjärjestelmän (desimaali) tai 16-järjestelmän lukuja (heksadesimaali).

| Binääri | Heksadesimaali | Desimaali |
|---|---|---|
11111111 | FF | 255
00000000 | 00 | 0

Binääriluvut ovat 2:n potensseja, esim. `1011 0011` luetaan oikealta vasemmalle: 
1 x 2<sup>0</sup> + 1 x <sup>1</sup> + 0 x 2<sup>2</sup> + 8 x 2<sup>3</sup> + 1 x <sup>4</sup> + 1 x 2<sup>5</sup> + 0 x 2<sup>6</sup> + 1 x 2<sup>7</sup> = 1 + 2 + 0 + 16 + 32 + 128 = 179
