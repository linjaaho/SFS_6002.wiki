# LIITE T: Tasasähkön vaarat

Perinteisten varavoima-akustojen lisäksi tasajännitejärjestelmät ovat yleistyneet ja niitä käytetään esimerkiksi
* aurinkosähköjärjestelmissä,
* sähköajoneuvoissa,
* akkuenergiavarastoissa ja
* datakeskusten paikallisessa sähköjakelussa.

Tasasähkö eroaa 50 Hz vaihtosähköstä turvallisuuden kannalta muun muassa seuraavasti:
* vaihtovirta aiheuttaa pienemmällä virranvoimakkuudella haitallisia vaikutuksia ihmiskehoon kuin tasavirta
* tasasähkövalokaari ei sammu yhtä helposti kuin vaihtosähkövalokaari, koska jännite ei käy välillä nollassa
* edellä mainitusta syystä tasasähkölle on käytettävä sille soveltuvia sulakkeita ja kytkinlaitteita
* tasasähkövalokaari ei pidä yhtä voimakasta ääntä kuin vaihtosähkövalokaari
* tasajännite on vaikeampi tai mahdoton havaita kosketuksettomilla sähkömagneettiseen kenttään perustuvilla jännitteentoteajilla 

Osassa tasasähköjärjestelmiä kaikkia töitä ei ole mahdollista tehdä jännitteettömänä: esimerkiksi aurinkopaneelit tuottavat jännitteen aina kun niihin osuu heikkoakin valoa, ja toimintakuntoisissa akuissa on aina jännite. Mikäli työssä on sähköiskun tai valokaaren vaara, se tulee tehdä jännitetyönä. Valokaarivaara on arvioitava kohdan B.6 ja suojavarusteet valittava kohdan 4.6 mukaisesti.

Pienten akkuenergiavarastojen ja varavoima-akustojen oikosulkuvirta on tyypillisesti vähintään tuhansia ampeereja ja tehokkaan sähköauton akun tai suuren energiavarastoakuston oikosulkuvirta voi olla jopa muutamia kymmeniä tuhansia ampeereja.

Turvallisin ratkaisu on käyttää jännitteettömyyden toteamiseen sellaista standardin SFS-EN 61243-3 mukaista jännitteenkoetinta, joka havaitsee automaattisesti sekä tasa- että vaihtojännitteen.

Tasasähköliittimiä ja -liitoksia ei tule avata eikä sulkea niin, että kytkentä- tai katkaisuvalokaari voi vaurioittaa niitä.

# T.2 Työt aurinkosähköjärjestelmän tasasähköosassa

Aurinkopaneeli tuottaa jännitteen aina kun siihen osuu valoa, mikä on otettava huomioon työskenneltäessä. Kaikki järjestelmäkomponentit oletetaan jännitteisiksi suurimmalla tasajännitteellä, kunnes jännitteettömyys on varmistettu.

HUOM. Ohjeita turvalliseen työskentelyyn aurinkosähköjärjestelmässä annetaan standardin SFS-EN IEC 62446-2 liitteessä E.

Pienissä aurinkosähköjärjestelmissä tasasähköosan paneeliketjun oikosulkuvirta on tyypillisesti yli kymmenen ampeerin suuruusluokkaa jolloin valokaarienergia on pieni. Paneeliketjujen rinnankytkentä osapaneelistoksi kasvattaa oikosulkuvirtaa useisiin kymmeniin ampeereihin. Tasasähköosan ylivirtasuojaus on tavallisesti toteutettu mitoittamalla johdot ja liittimet kestämään suurin mahdollinen oikosulkuvirta, joten vikatapauksessa järjestelmässä voi palaa valokaari pitkäänkin, mikä aiheuttaa tulipalovaaran.

Mikäli tasasähköosakokonaisuuden suurin avoimen piirin jännite on yli 120 volttia, työssä on huomioitava sähköiskun vaara ja työ tehtävä tarvittaessa jännitetyönä. Verkkoon kytkettävän aurinkosähköjärjestelmän rakentaminen on aina sähköalan ammattihenkilön sähkötyötä. Kosketussuojattujen tasasähköliittimien liittämistä ja irrottamista virrattomana ei pidetä jännitetyönä. 

Aurinkosähköjärjestelmän rakenne ja toiminta on selvitettävä ennen työn aloittamista. Esimerkiksi mikroinverttereihin perustuvassa järjestelmässä ei ole laajaa tasasähköosaa vaan paneelit on kytketty suoraan verkkojännitteen tuottaviin inverttereihin.

# T.3 Akkutyöt

Kaikissa akkutöissä on olemassa pieni riski: esimerkiksi auton 12 V lyijyakun oikosulkeminen voi aiheuttaa palovamman ja akun räjähdyksen happoroiskeineen tai 3,7 V litiumioniakun mekaaninen vaurioittaminen tulipalon.

Ennen työn aloittamista on tunnettava akun rakenne ja sähköiset ominaisuudet ja arvioitava työhön liittyvät riskit. Arvioinnissa ja työn suunnittelussa on otettava huomioon ainakin:
* Akun rakenteeseen liittyvät vaarat: kuinka lähellä eri potentiaalissa olevat johtavat osat ovat toisistaan ja kuinka niiden koskettaminen toisiinsa estetään työn aikana.
* Onko akussa ylivirtasuoja ja onko akku mahdollista oikosulkea niin, että ylivirtasuoja ohittuu.
* Virhekytkennän mahdollisuudet osia vaihdettaessa: onko rakenne sellainen, että akussa on mahdollista kytkeä kennoja tai moduuleja väärin päin tai oikosulkea niitä silmukaksi.
* Sähköiskuvaara: mikäli johtavat eri potentiaalissa olevat osat ovat kosketettavissa samanaikaisesti, tulee työ tehdä jännitetyönä asianmukaisine suojavarusteineen.
* Onko riskiä mahdollista pienentää jakamalla akku osiin avaamalla sähköisiä liitoksia, jolloin suurin järjestelmässä oleva jännite pienenee.

Akun oikosulkuvirtaa ei ole mahdollista mitata tavallisella asennustesterillä paikan päällä kuten vaihtosähköverkkojen tapauksessa voidaan. Tämän johdosta järjestelmän valmistajan tulisi ilmoittaa akuston oikosulkuvirta, valokaarienergia ja tarvittavat suojavarusteet.

Mikäli akku on vaurioitunut mekaanisesti niin että sen kotelon muoto on muuttunut tai on muuten syytä epäillä, että akku on voinut vaurioitua sisäisesti niin, että virtakiskot tai kaapelit ovat vaurioituneet ja/tai liikkuneet niin että akussa on oikosulun tai sähköiskun vaara, tulee akkua käsitellä kuten jännitteistä työkohdetta.

Lisäksi kolhittu, kastunut tai muuten vaurioitunut akku muodostaa tulipaloriskin.

Akkutyössä on aina huomioitava mahdollisen maavuodon aiheuttama riski. Esimerkiksi tilanne, jossa työtä tehdään parina, ja toinen työntekijä koskettaa negatiivista potentiaalia ja toinen positiivista, on mahdollista saada sähköisku maan kautta virran kulkiessa molempien työntekijöiden läpi.

Kaikissa akkutöissä, joihin liittyy lieväkin valokaarivaara, on käytettävä vähintään suojalaseja ja vaikeasti syttyvää asua, kuten puuvillahaalaria.


# T.4 Sähköajoneuvojen akkutyöt

Sähköauton akun sisäisissä korjaustöissä on ensisijaisesti noudatettava ajoneuvon tai akun valmistajan työohjeita. Näistä poikkeavia tai näitä täydentäviä ohjeita laadittaessa noudatetaan kohdan U.2 ohjeiden laadintaa koskevia vaatimuksia. 

Mikäli sähköauton akun oikosulkuvirtaa ja valokaarienergiaa ei tunneta ja työssä on mahdollista oikosulkea akku ilman että nopea sulake katkaisee oikosulkuvirran, on valokaarivaarallisissa töissä käytettävä vähintään 40 J/cm2 (9 cal/cm2) valokaarisuoja-asua, käsineitä ja soveltuvaa kasvosuojainta, joka suojaa myös hiuksia.

Sähköajoneuvojen akkuja tulee käsitellä niin, että akun lämpöryntäysvaara ja siihen liittyvä tulipalon vaara on otettu huomioon. Akkutyöt on suoritettava niihin soveltuvissa tiloissa, tiloissa työskentelevät on koulutettava toimimaan lämpöryntäys- ja tulipalotilanteessa ja toimintaa on harjoiteltava säännöllisesti.

# T.5 Kondensaattorit ja vastaavat energiaa varastoivat komponentit

Mikäli järjestelmässä on suuria kondensaattoreita tai superkondensaattoreita, tulee niiden varauksen purkautumista odottaa tai varaus purkaa soveltuvalla työkalulla. Jännitteettömyys on todettava ennen työn aloitusta. Tarvittaessa työ tulee tehdä jännitetyönä.

# Kirjallisuutta

Tasasähkön valokaarienergian arvioimisesta on ohjeistusta julkaisuissa NFPA 70E sekä L. B. Gordon: Modeling the Dynamic Behavior of DC Arcs", IEEE Transactions on Industry Applications (2024). 