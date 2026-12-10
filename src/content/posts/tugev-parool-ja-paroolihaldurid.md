---
title: Tugev parool ja paroolihaldurid
description: Mis on tugev parool, miks "P@rool123" seda pole ja kuidas paroolihaldur ning pääsuvõtmed (passkeys) aitavad oma kontosid päriselt kaitsta.
published: 2026-08-03
updated: 2026-12-10
category: Turvalisus
tags:
  - turvalisus
  - paroolid
  - algajale
draft: false
lang: et
author: sergei
---

Enamik inimesi teab, et "123456" on halb parool. Vähem teatakse, miks "P@rool2026!" — mis tundub tugev — on tegelikult samuti nõrk, ja miks lahendus pole parem parool, vaid teistsugune süsteem.

## Miks "keeruline" ei tähenda "tugev"

Parooli tugevus ei tule sellest, kui palju erimärke seal on, vaid sellest, kui raske on seda ära arvata või läbi proovida. "P@rool2026!" järgib tuttavat mustrit — suur täht alguses, tavaline sõna, erimärk lõpus — ja just selliseid mustreid proovivad ründajate programmid esimesena.

Palju tugevam on pikk, juhuslik ja unikaalne parool: midagi sellist nagu `7kv-tempel-vaas-93qz`, mida ei ole võimalik meelde jätta ega mustri järgi ära arvata. Probleem on ilmne — sellist parooli ei jäta keegi pähe, iga konto jaoks eraldi.

### Meeldejääv ja tugev: juhuslikud sõnad

Kui parooli on vaja päriselt meeles pidada (näiteks arvuti sisselogimine või paroolihalduri peasalasõna), on hea valik **paroolifraas** — mitu juhuslikku sõna järjest, näiteks `kalkun-deemon-maasikas`. Pikkus teeb sellise parooli tugevaks, kuigi see koosneb tavalistest sõnadest, ja kummalist pilti on lihtne meelde jätta.

Paar reeglit, et see ka päriselt toimiks:

- **Sõnad peavad olema päriselt juhuslikud.** "Minu-kass-Miisu" või tuntud tsitaat on kerge ära arvata. Lase sõnad valida paroolihalduri generaatoril või vali need täringu ja sõnaloendi abil.
- **Mida rohkem sõnu, seda tugevam.** Kolm sõna on miinimum; olulisemate kontode puhul (e-post, paroolihaldur) kasuta nelja või viit.
- **Ka paroolifraas peab olema unikaalne** — ära kasuta sama fraasi mitmes kohas.

## Sellepärast ongi olemas paroolihaldurid

Paroolihaldur on rakendus, mis genereerib ja salvestab sinu eest juhuslikke, unikaalseid paroole iga konto jaoks — sina pead meeles pidama ainult ühe peasalasõna (master password), mis avab kogu halduri sisu. Kõik muu käib automaatselt: haldur täidab parooli ise, kui logid teenusesse sisse, ja hoiatab, kui mõni parool on nõrk või on juba lekitatud.

See lahendab kaks levinud probleemi korraga:

1. **Sama parooli taaskasutamine.** Kui kasutad üht parooli mitmes kohas ja üks nendest teenustest satub rünnaku alla ning lekitab sinu parooli, saavad ründajad sama kombinatsiooniga proovida kõiki teisi sinu kontosid. Unikaalne parool iga koha jaoks tähendab, et üksik leke ei mõjuta teisi kontosid.
2. **Nõrgad, kergesti meeldejäävad paroolid.** Kui haldur genereerib parooli sinu eest, pole vaja seda meelde jätta — nii pole ka põhjust seda lihtsaks teha.

## Veel parem: pääsuvõtmed (passkeys)

Üha rohkem teenuseid pakub parooli asemel **pääsuvõtit** (ingl.k. *passkey*). Pääsuvõti on krüptograafiline võtmepaar: üks osa jääb sinu seadmesse või paroolihaldurisse, teine teenuse serverisse. Sisse logides kinnitad end lihtsalt sõrmejälje, näotuvastuse või telefoni PIN-koodiga — parooli pole vaja ei meelde jätta ega sisestada.

Pääsuvõtmel on paroolide ees kaks suurt eelist:

1. **Seda ei saa välja petta.** Pääsuvõti on seotud konkreetse veebilehe aadressiga, nii et isegi kõige usutavam [andmepüügileht](/turvalisus/andmepuuk/) ei saa seda kasutada.
2. **Seda ei saa lekkida.** Teenuse serveris on ainult avalik võti, millest pole ründajale kasu — isegi kui teenus häkitakse, ei satu sinu sisselogimisandmed ohtu.

Pääsuvõtmed pole enam katsetus: FIDO Alliance'i 2026. aasta uuringu järgi on umbes kolm neljandikku tarbijatest juba vähemalt ühel kontol pääsuvõtme sisse lülitanud. Neid toetavad Google'i, Apple'i ja Microsofti kontod ning paljud suured veebiteenused, ja enamik paroolihaldureid oskab pääsuvõtmeid ka salvestada ja seadmete vahel sünkroonida.

## Mida teha täna

- Vali üks usaldusväärne paroolihaldur ja alusta selle kasutamist vähemalt kõige olulisemate kontode (e-post, pangandus, sotsiaalmeedia) jaoks.
- Loo peasalasõna, mis on pikk, kuid sinu jaoks meeldejääv — näiteks neli juhuslikku sõna koos.
- Lisa kaheastmeline autentimine kõikjal, kus see on saadaval — parool üksi ei kaitse sind enam, kui keegi seda juba teab.
- Lase halduril otsida taaskasutatud ja lekkinud paroole ning vaheta need järk-järgult välja.
- Kui teenus pakub pääsuvõtit (otsi turvaseadetest "Passkey" või "Pääsuvõti"), lülita see sisse — alusta oma e-posti kontost.

See on üks lihtsamaid turvalisuse harjumusi, mis nõuab ühekordset seadistamist ja annab pideva kaitse — ilma, et peaksid iga päev midagi rohkem tegema.
