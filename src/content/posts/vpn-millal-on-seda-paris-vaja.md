---
title: Mille eest VPN kaitseb (ja mille eest mitte)?
description: VPN kaitseb sinu liiklust avalikus WiFi-s ja peidab sirvimise internetiteenuse pakkuja eest. Andmepüügi, pahavara ja nõrkade paroolide eest see ei kaitse.
published: 2026-08-04
updated: 2026-12-10
category: Privaatsus
tags:
  - privaatsus
  - vpn
  - algajale
draft: false
lang: et
author: sergei
---

VPN-ide (Virtual Private Network) reklaamid lubavad sageli kõike korraga: turvalisust, privaatsust, kaitset häkkerite eest, ligipääsu kogu maailma sisule. Osa sellest on tõsi, osa on turundus. Kasulik on teada, mida VPN tegelikult teeb, enne kui otsustad, kas ja millal seda kasutada.

## Milliste ohtude eest kaitseb VPN-i (virtuaalne privaatvõrk) kasutamine?

Lühike vastus: VPN kaitseb sinu internetiühendust teel sinu seadmest VPN-serverini. See tähendab, et **avalikus WiFi-võrgus ei saa keegi su liiklust pealt kuulata**, **internetiteenuse pakkuja ei näe, milliseid lehti külastad**, ja **veebilehed ei näe sinu päris IP-aadressi ega asukohta**. VPN ei kaitse andmepüügi, pahavara ega nõrkade paroolide eest — need on eraldi probleemid, mida käsitleme allpool.

## Mida VPN päriselt teeb

VPN loob krüpteeritud "tunneli" sinu seadme ja VPN-pakkuja serveri vahel. Kogu sinu internetiliiklus liigub selle tunneli kaudu, enne kui jõuab avalikku internetti. Kaks praktilist tagajärge:

1. **Sinu internetiteenuse pakkuja (ja avalik WiFi võrk, kui oled kohvikus või lennujaamas) ei näe, milliseid lehti sa külastad** — nad näevad ainult, et ühendud VPN-serveriga.
2. **Veebilehed, mida külastad, näevad VPN-serveri IP-aadressi, mitte sinu enda oma** — seetõttu tundub, nagu asuksid VPN-serveri asukohas, mitte sinu tegelikus asukohas.

## Millal see on päriselt kasulik

**Avalikus WiFi-s.** Kohviku, lennujaama või hotelli avalikus võrgus liikuv liiklus on sageli halvasti kaitstud — VPN lisab siin reaalset kaitset, kuna keegi samas võrgus ei saa sinu liiklust pealt kuulata. 

:::quote{author="Sergei"}
Ära kunagi kasuta avalikke paroolita (ja tegelikult ka parooliga) WiFi-võrke ilma VPN-ita. Olles ise reisil logisin niimoodi lennujaamas sisse oma Facebook Ads kontole ning minu kontoandmed lekkisid kuna polnud turvalist ühendust vahel. Järgmisel päeval avastasin, et minu kontolt on kulutatud üle 400 euro reklaamide peale, millega minu ettevõttel polnud mingit seost.
::: 

**Kui internetiteenuse pakkuja müüb sirvimisandmeid.** Mõnes riigis on see levinud praktika. VPN peidab selle info pakkuja eest.

**Reisides, kui vajad ligipääsu koduriigi teenustele.** Kui mõni teenus (nt pangandus või striimimine) on saadaval ainult teatud riigist, võib VPN aidata simuleerida asukohta. Samamoodi pakuvad mõned striimisteenused erinevat sisu erinevates riikides.

## Mida VPN EI tee

**Ei tee sind anonüümseks.** VPN-pakkuja ise näeb sinu tegelikku liiklust — usaldad lihtsalt üht ettevõtet teise asemel. Kui pakkuja logib sinu tegevust ja see lekib või müüakse, oled sama haavatav kui enne.

**Ei kaitse andmepüügi ega pahavara eest.** VPN krüpteerib ühenduse, aga ei kontrolli, kas link, millele klõpsad, on pettus. See on eraldi probleem (vt [andmepüügi artikkel](/turvalisus/andmepuuk/)).

**Ei asenda tugevaid paroole ega kahefaktorilist autentimist.** VPN kaitseb liiklust teel, mitte sinu kontosid.

## Kokkuvõte

VPN on kasulik tööriist konkreetsete probleemide jaoks — peamiselt avalikus võrgus liikumine ja internetiteenuse pakkuja eest liikluse peitmine. See ei ole üldine "turvalisuse nupp", mis lahendab kõik korraga. Kui valid VPN-i, vali usaldusväärne pakkuja, kes ei logi sinu liiklust — sest lõppude lõpuks pead sa kedagi ikkagi usaldama.
