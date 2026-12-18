---
title: "Kas tehisintellekt murdis krüptograafia? Mis on ohus ja mis mitte"
description: AI-laborid leidsid 2026. aastal krüptograafiast uusi nõrkusi. Ülevaade, kui ohustatud on AES, RSA, ECC ja Bitcoin ning mis on ajakava.
published: 2026-12-18
category: Krüptograafia
tags:
  - krüptograafia
  - tehisintellekt
  - kvantarvutid
  - krüptorahad
draft: false
lang: et
author: sergei
---

**Lühike vastus: teadaolevalt ei ole internet lahti murtud. Üks laialt kasutatav krüptograafia liik on aga tõsise küsimärgi all, ja üleminek uutele algoritmidele, mis pidi võtma kümmekond aastat, käib nüüd palju kiiremini.** Avalikult ei ole näidatud ühtegi praktilist rünnakut, mis murraks tänapäeval kasutatavad algoritmid soovitatud võtmepikkusega.

*Seis 18. detsembril 2026. Teema muutub kiiresti ja osa infost pole avalik.*

## Mis juhtus

- **28. juuli.** Anthropic [avaldas](https://www.anthropic.com/research/discovering-cryptographic-weaknesses), et nende mudel leidis rünnaku allkirjaalgoritmi kandidaadile HAWK ning kiirema rünnaku AES-128 lihtsustatud versioonile (7 ringi 10-st). Kumbki ei ohusta tänaseid süsteeme.
- **30. november.** Anthropic avaldas teoreetilise kvantrünnaku matemaatikale, millel põhinevad uued kvantkindlad standardid ML-KEM ja ML-DSA. Sõltumatu ekspertrühma [hinnangul](https://cirg.org/statements/1/) nõuab see palju rohkem arvutusi kui varem tuntud rünnakud ega ole praktiline.
- **2. detsember.** USA ametid [teatasid](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), et AI-ettevõtete avastused mõjutavad osa praegu kasutatavast krüptograafiast, kuid ei kujuta endast kohest ja laialdast ohtu. NSA [soovitas](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) kiirendada üleminekut kvantkindlatele algoritmidele.
- **5. detsember.** Anthropic ja OpenAI [kinnitasid](https://www.anthropic.com/news/joint-statement-cryptography), et leidsid eraldi nõrkusi internetti kaitsvas krüptograafias. Algoritmi nad ei nimetanud ja meetodit ei avaldanud.

## Mis algoritm on kahtluse all

Ametlikult pole seda öeldud. New York Timesi [andmetel](https://www.yahoo.com/news/science/articles/anthropic-openai-encryption-finding-involves-113049428.html) on tegu **ECC-ga** (ingl.k. *elliptic-curve cryptography*, eesti keeles elliptkõverate krüptograafia). Osa lehe allikatest väidab, et rünnak on praktiline ja töötab tavaarvutitel, üks neist aga, et ohus on ainult nõrgem variant. Kumbki labor pole seda kinnitanud.

ECC on avaliku võtme krüptograafia liik, mis täidab sama ülesannet kui RSA: selle abil lepivad seadmed kokku ühise võtme ja kontrollivad digiallkirju. ECC võtmed on palju lühemad, mistõttu on see levinud telefonides, veebis ja krüptorahades. ECC pole üks algoritm, vaid terve pere: nimed nagu P-256, P-384, Curve25519 ja secp256k1 tähistavad selle eri variante ehk kõveraid, mille tugevus on erinev.

Samale viitavad kaudsed märgid: NSA [palub](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html) kaardistada kõik ECC variandid peale P-384 ja P-521, ning Chrome [lõpetab](https://blog.google/security/keeping-https-connections-safe-in-chrome/) 15. märtsil 2027 P-256 võtmega sertifitseerijate usaldamise.

Lisaks avaldas Tsinghua ülikooli teadlane 16. detsembril AI abiga koostatud [töö](https://www.kaiyizhang.com/articles/discrete-logarithms.html), mis kirjeldab uut tavaarvuti rünnakut ECC vastu. Autori enda hinnangul on see 256-bitise ECC puhul seni tuntud meetodist aeglasem, ja sõltumatult pole tööd veel kontrollitud.

## Algoritmid ükshaaval

| Algoritm | Mida kaitseb | Tavaarvuti oht | Kvantarvuti oht |
|---|---|---|---|
| AES | Failid, kettad, WiFi, veebiliikluse sisu | Madal | Madal, eriti AES-256 |
| SHA-256 | Andmete terviklus, Bitcoini kaevandamine | Madal | Madal |
| RSA-2048 ja pikemad | Veebisertifikaadid, allkirjad | Murdmist pole näidatud | Kõrge |
| 256-bitine ECC (P-256, Ed25519, X25519, secp256k1) | Veeb, sõnumid, pääsuvõtmed, Bitcoin ja Ethereum | **Ebaselge: suurim küsimärk** | Kõrge |
| Tugevam ECC (P-384, P-521) | Riiklikud ja kõrgema turbega süsteemid | Praegu soovitatud ajutine varuvariant | Kõrge |
| ML-KEM, ML-DSA | Uued kvantkindlad ühendused ja allkirjad | Madal | Teoreetiline, mitte praktiline |

Hinnangud on minu kokkuvõte viidatud allikatest, mitte ametlik reiting.

Muster on selge: **sümmeetriline krüpteerimine ja räsifunktsioonid peavad hästi vastu, avaliku võtme krüptograafia on nõrk koht.** Kvantkindlate standardite kohta [ütles](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) USA standardiinstituut NIST 3. detsembril, et usaldab neid endiselt.

## Mida see tähendab krüptorahale

Bitcoin ja Ethereum tõestavad omandiõigust ECC abil, täpsemalt selle variandiga secp256k1. Kes suudaks avalikust võtmest privaatvõtme arvutada, saaks raha ära viia. Ükski ametlik allikas pole öelnud, et just see variant oleks murtud, kuid turg reageeris tugevalt: bitcoini hind [langes](https://www.yahoo.com/news/science/articles/anthropic-openai-encryption-finding-involves-113049428.html) 3.–5. detsembril umbes 30%.

- **Kõige haavatavamad on mündid, mille avalik võti on juba plokiahelas näha.** Bitcoini arendajate [dokumendi](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki) järgi oli neid 2026. aasta märtsis üle 34% kõigist bitcoinidest.
- **Kvantarvuti jaoks vajalik masin väheneb paberil kiiresti.** Google'i teadlaste märtsikuise [hinnangu](https://arxiv.org/abs/2603.28846) järgi piisaks alla 500 000 füüsilisest kvantbitist. Detsembris [arvutasid](https://arxiv.org/abs/2612.13694) nad, et 13 omavahel ühendatud kvantarvutit leiaks võtme umbes 21 sekundiga. Selliseid masinaid veel ei ole.
- **Bitcoin** alles arutab lahendust. 17. detsembril avaldatud [kavand](https://www.tftc.io/waystone-bitcoin-post-quantum-upgrade-wuille-shrincs) lisaks tugevama ECC variandi ja valikulise kvantkindla allkirja. Arendajad lubavad terviklikku ettepanekut jaanuari lõpuks, kuid kasutuselevõtu kuupäeva pole.
- **Ethereum** liigub kiiremini ja konkreetsema plaaniga, sellest allpool.

Bitcoini kaevandamine kasutab SHA-256 ja see pole samal viisil ohus.

### Ethereumi plaan: esimene PQAI uuendus 2027. aasta alguses

Ethereum on maailma suurim nutilepingute platvorm, seega ei puuduta selle üleminek ainult ETH omanikke, vaid ka stabiilseid münte, tokeneid ja rakendusi, mis selle peal töötavad. Uuenduste programm kannab nime **PQAI** ehk kaitse nii kvantarvutite (*post-quantum*) kui ka tehisintellekti vastu.

Veel septembris oli [eesmärk](https://blog.ethereum.org/2026/09/07/protocol-priorities) 2029. aasta detsember. Nüüd on [plaan](https://pq.ethereum.org/transition/) selline:

- **2027. aasta I kvartal: Hegotá.** Esimene PQAI uuendus. Kontod saavad hakata kasutama räsifunktsioonidel põhinevaid kvantkindlaid allkirju praeguste ECC-põhiste allkirjade (ECDSA) asemel ja validaatorid registreerida uued võtmed.
- **2027. aasta I või II kvartal: Izar.** Kvantkindlaks peaks muutuma ka see, kuidas validaatorid plokke kinnitavad. Kahe tehnilise lahenduse vahel pole veel valitud.
- **2027. aasta esimene pool:** siht, milleks kogu Ethereum peaks olema kvantkindel.

Esimesed testvõrgud juba töötavad, kuid **I kvartal on Ethereum Foundationi eelistatud siht, mitte kinnitatud kuupäev.** Spetsifikatsioon loodetakse lukustada 29. detsembril ja arendajad ütlevad ise, et seda ei saa garanteerida.

ETH omanik ei pea Ethereumi [juhise](https://pq.ethereum.org/) järgi praegu enamasti midagi tegema: uuendus jõuab kohale tavalise rahakoti kaudu. Kes palub sul võtmeid „migreerida" või „registreerida", on pettur.

## Mida see tähendab kõigele muule

**Veeb ja sõnumid.** Suur osa on juba kaitstud: Cloudflare'i [andmetel](https://blog.cloudflare.com/project-quantum-leap/) kasutab kvantkindlat võtmevahetust 73% nende võrku jõudvatest inimeste ühendustest. Sertifikaatide ja allkirjade uuendamine on alles ees.

**Vanad salvestatud andmed.** Ründaja võib krüpteeritud liiklust täna koguda ja hiljem avada. Seepärast on kiire just seal, kus info peab saladuses püsima aastaid: terviseandmed, ärisaladused, riigisaladused.

**Eesti e-riik.** RIA [andmetel](https://www.ria.ee/blogi/kruptograafiaekspert-selgitab-mida-tahendavad-ai-avastused-tanastele-kruptolahendustele) kasutab ID-kaart ECC varianti P-384, Mobiil-ID varianti P-256 ja Smart-ID RSA-d. Riik [kiirendab](https://www.err.ee/1610224939/riigiasutused-hakkavad-kiirkorras-e-teenuste-turvaalgoritme-parandama) avaliku sektori üleminekut: varasema 2030. ja 2035. aasta asemel on uus viimane tähtaeg 2028. Esimeses järjekorras on umbes 170 kriitilist süsteemi.

## Ajakava

| Aeg | Mis peaks juhtuma |
|---|---|
| Jaanuar 2027 | Bitcoini arendajate lubatud kvantkindluse ettepanek |
| 15. märts 2027 | Chrome lõpetab P-256 sertifitseerijate usaldamise |
| 2027. aasta I kvartal | Ethereumi esimene PQAI uuendus Hegotá (siht, kuupäev kinnitamata) |
| 2027. aasta esimene pool | Kogu Ethereumi kvantkindluse siht; Anthropicu ja OpenAI enda üleminek |
| 2027 | Cloudflare'i täielik üleminek (varem 2029) |
| 2028 | Eesti avaliku sektori süsteemide uuendamise viimane tähtaeg |
| 2029 | Google Cloudi eesmärk |
| 2030 | PPA siht kvantkindlate ID-kaartide jaoks |
| 2030. aasta lõpp | EL-i [tähtaeg](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) kõrge riskiga süsteemidele |
| Pärast 2030 / pärast 2035 | NIST [ei soovita enam / keelab](https://csrc.nist.gov/pubs/ir/8547/final) RSA ja ECC oma standardites |

NIST on lubanud oma tähtaegu peagi karmistada. Seda, millal valmib piisavalt võimas kvantarvuti või millal avaldatakse AI-laborite leitud rünnak, ei tea praegu keegi kindlalt.

## Mida sina saad teha

1. **Uuenda telefon, arvuti, brauser ja äpid.** Uued algoritmid jõuavad sinuni just uuendustega.
2. **Ära loobu pääsuvõtmetest, paroolihaldurist ega ID-kaardist.** Andmepüük ja korduvkasutatud paroolid on endiselt palju tõenäolisem oht.
3. **Kui hoiad krüptoraha ise, ära kasuta Bitcoini aadresse korduvalt** ja hoia rahakoti tarkvara värske.
4. **Ära usu „kvantkindla rahakoti" pakkumisi, mis küsivad taastefraasi.** Hirm on [petturitele](/turvalisus/andmepuuk/) hea tööriist, ja päris uuendus ei küsi seda kunagi veebilehel ega kirja teel.
5. **Kui haldad veebilehte,** kontrolli enne märtsi, kas sertifikaadi ahelas on P-256 võtmega sertifitseerija, ja lülita sisse hübriidne kvantkindel võtmevahetus.

## Korduma kippuvad küsimused

### Kas minu ID-kaart on endiselt turvaline?

PPA [kinnitusel](https://www.err.ee/1610216455/ppa-loodab-kvantarvutikindlad-id-kaardid-kasutusele-votta-2030-aastaks) jah: väljastatud kaardid on turvalised ja kehtivad praeguse seisuga oma kehtivusaja lõpuni. ID-kaart kasutab ECC tugevamat varianti P-384, mida NSA ülevaatamist vajavate hulka ei arvanud. Piisavalt võimas kvantarvuti murraks aga ka selle.

### Kas pean ID-kaardi välja vahetama?

Praegu mitte. PPA valmistab ette kvantkindlaid kiipe ja arvestab, et üleminekuks ollakse valmis 2030. aastaks. RIA vaatab samal ajal [üle](https://www.err.ee/1610224939/riigiasutused-hakkavad-kiirkorras-e-teenuste-turvaalgoritme-parandama), kas ID-kaart, Mobiil-ID ja Smart-ID vajavad varem tugevamaid algoritme, seega võib plaan muutuda.

### Kas Mobiil-ID ja Smart-ID on ohus?

Mobiil-ID kasutab P-256, mille kohta liigub kõige rohkem oletusi, Smart-ID aga RSA-d. RIA eksperdi [selgituse](https://www.ria.ee/blogi/kruptograafiaekspert-selgitab-mida-tahendavad-ai-avastused-tanastele-kruptolahendustele) järgi pole kinnitatud, et avastused P-256 puudutavad, ja teadaolevalt pole kasutatavale krüptograafiale vahetut ega laiaulatuslikku ohtu. Kui soovid olla ettevaatlik, kasuta Mobiil-ID asemel ID-kaarti või Smart-ID-d, kuid ükski asutus pole seda soovitanud.

### Kas e-valimised on turvalised?

Teaduste akadeemia küberturvalisuse komisjoni juhi Dan Bogdanovi [sõnul](https://news.err.ee/1610222176/expert-estonia-s-parliamentary-elections-system-not-vulnerable-to-new-cryptography-threats) ei kasuta e-hääletuse süsteem seda tüüpi krüptograafiat, mille kohta nõrkustest on räägitud. Riigikantselei hinnangul ei ole 2027. aasta märtsi valimiste turvalisus praeguse info põhjal ohus.

### Kas minu vanad digiallkirjad jäävad kehtima?

Ükski asutus pole teatanud, et need kehtetuks muutuksid. Allkirjale lisatud ajatempel aitab tõestada, millal see anti. Kui algoritm aja jooksul nõrgeneb, saab allkirja uue ajatempliga [üle tembeldada](https://www.ria.ee/sites/default/files/documents/2025-10/eID-okosusteem-lisadega-2025.pdf). Pikalt säilitatavate lepingute puhul tasub RIA juhistel silma peal hoida.

### Kas ID-kaardiga krüpteeritud failid on kaitstud?

Täna jah, aga pikaks säilitamiseks see ei sobi. RIA [materjali](https://www.ria.ee/sites/default/files/documents/2026-11/Krupteerimislahendus-CDOC2-Tonis-Reimo-19-11-2026.pdf) järgi on ID-kaardiga krüpteerimine kvantarvutiga murtav, parooliga krüpteerimine aga juba kvantkindel. DigiDoc4 uuemad versioonid võimaldavad faili krüpteerida parooliga CDOC2 vormingus. Kasuta siis [tugevat parooli](/turvalisus/tugev-parool-ja-paroolihaldurid/).

### Kas Bitcoin on lahti murtud?

Ei, avalikult teadaolevalt mitte. Bitcoini allkirjad põhinevad siiski ECC-l, seega on mure põhjendatud ja võrk vajab uuendust. Keegi pole kinnitanud, et leitud nõrkus Bitcoini kasutatavat varianti puudutab.

### Kas peaksin oma bitcoinid teisele aadressile viima?

Kui oled samalt aadressilt juba raha saatnud ja sinna on jääk alles, on selle avalik võti nähtav. Selle jäägi viimine uuele, seni kasutamata aadressile vähendab riski. Erand on Taproot-aadressid (algavad `bc1p`), mille puhul on võti näha kohe. Tee seda rahulikult ja ainult oma tavalises rahakotis: kiirustades tehtud viga või pettus on praegu tõenäolisem kahju.

### Kas külmrahakott kaitseb selle ohu eest?

Ainult osaliselt. [Külmrahakott](/kruptorahad/kulmrahakoti-esimene-kogemus/) hoiab privaatvõtit pahavara ja häkkerite eest, kuid ei takista kedagi seda avalikust võtmest välja arvutamast, kui selline rünnak kunagi võimalikuks saab. Selle vastu aitab plokiahela enda uuendus.

### Kas pean oma paroolid ära vahetama?

Selle uudise pärast mitte. Nõrkused puudutavad avaliku võtme krüptograafiat, mitte sinu paroole. Vaheta paroolid, mida kasutad mitmes kohas või mis on lekkinud.

Kui mõisted on võõrad, alusta artiklist [mis on krüptograafia](/kruptograafia/mis-on-kruptograafia/). See artikkel ei ole investeerimisnõuanne.
