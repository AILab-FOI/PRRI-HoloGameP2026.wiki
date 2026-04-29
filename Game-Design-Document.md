<div align="center"> 

<br><br>

**SVEUČILIŠTE U ZAGREBU**  
**FAKULTET ORGANIZACIJE I INFORMATIKE**  
**VARAŽDIN**

</div>

<br><br><br><br>

<div align="left">

**Kolegij: Platforme za razvoj računalnih igara**

**Tim: G1P2** 

**Članovi:**
- Lovro Đurđević
- Bartol Juraga
- Petra Knežević
- Fran Lesjak
- Karlo Tukša
- Lorna Zbodulja
- Jakov Zoričić

</div>

<br><br><br><br><br>

<div align="center">

# REVOLUTION

## GAME DESIGN DOCUMENT

</div>

<br><br><br><br>

<div align="right">

**Mentor:**  
Prof. dr. sc. Markus Schatten

</div>

<br><br><br><br><br><br>

<div align="center">

**Varaždin, svibanj 2026.**

</div>

---

# Sadržaj

1. [Sažetak](#sažetak)
2. [Igranje](#igranje)
3. [Priča i okružje](#priča-i-okružje)
4. [Vizuali](#vizuali)
5. [Zvuk i glazba](#zvuk-i-glazba)
6. [Tehnički opis](#tehnički-opis)
7. [Plan razvoja](#plan-razvoja)
8. [Marketing i monetizacija](#marketing-i-monetizacija)
9. [Dodaci](#dodaci)
10. [Dnevnik promjena](#dnevnik-promjena)

---

# Sažetak

## Koncept igre

> *Revolution* je 3D platformer u steampunk okruženju razvijen za holografsku piramidalnu platformu. Igrač upravlja likom :contentReference[oaicite:0]{index=0} koji skače po balkonima zgrade, skuplja tokene i izbjegava opasnosti poput vlaka koji kruži oko objekta.

## Jedinstvenost

- prikaz igre na hologramskoj piramidi (4 strane)
- gameplay prilagođen 360° prikazu
- upravljanje putem mobilnog uređaja
- kombinacija vertikalnog i horizontalnog gameplaya
- vlak kao dinamička prepreka

## Ciljna publika

- studenti FOI-a  
- ljubitelji platformer igara  
- fanovi steampunk estetike  

---

# Igranje

## Osnovne mehanike igre

- kretanje lika  
- skakanje po platformama (balkonima)  
- skupljanje tokena  
- izbjegavanje vlaka  
- power-up (ugljen → povećana brzina)  

## Progresija igre

- igrač skuplja tokene  
- povećava se težina (vlak ubrzava i smeta više)  
- predviđen prelazak na viši level (nije implementiran)  

## Izazovi i nagrade

**Izazovi:**
- vlak kao hazard  
- pad s platforme  
- sve teži raspored platformi  

**Nagrade:**
- skupljeni tokeni  
- napredovanje kroz igru  
- osjećaj progresije  

## Sučelje i korisničko iskustvo (UI/UX)

- igra se prikazuje na sve 4 strane piramide  
- minimalan HUD (tokeni, stanje igre)  
- upravljanje putem mobilnog uređaja (web gamepad)  
- fokus na preglednost iz svih kutova  

---

# Priča i okružje

## Narativ

> Igrač preuzima ulogu Jamesa Watta koji se kreće kroz industrijski svijet parnih strojeva i skuplja tokene povezane s industrijskom revolucijom, izbjegavajući opasnosti moderniziranog mehaniziranog okruženja.

## Postavke svijeta

- steampunk industrijska zgrada  
- balkoni kao platforme  
- tračnice oko objekta  
- vlak koji kruži  
- mehanički elementi (cijevi, para, metal)  

## Likovi

| Lik | Uloga | Opis |
|---|---|---|
| James Watt | Igrač | Glavni lik koji skuplja tokene i skače po platformama |
| Lokomotiva | Protivnik | Kreće se po tračnicama i uzrokuje game over |

---

# Vizuali

## Vizualni stil

- steampunk estetika  
- bakreni i brončani tonovi  
- industrijski dizajn  
- inspiracija parnim strojevima  

## Dizajn likova

| Lik | Vizualni opis | Napomene |
|---|---|---|
| James Watt | Steampunk odjeća, industrijski stil | Prepoznatljiv povijesni lik |
| Lokomotiva | Parna lokomotiva s metalnim detaljima | Glavna prijetnja |

## Dizajni okružja

| Okružje | Opis | Vizualni elementi |
|---|---|---|
| Početni nivo | Zgrada s balkonima | Platforme, cijevi, metal |
| Tlo | Tračnice i vlak | Industrijski elementi |
| Okolina | Steampunk ambijent | Zupčanici, lokomotiva, ugljen |

---

# Zvuk i glazba

## Zvučni efekti

| Element | Opis zvuka |
|---|---|
| Skok | Kratki efekt |
| Skupljanje tokena | Pozitivan signal |
| Vlak | Zvuk pare i kretanja |
| Game over | Upozoravajući signal |
| Ambijent | Industrijski zvukovi |

## Glazba

- ambijentalna steampunk glazba  
- instrumentalna podloga  
- dinamičniji ton kod opasnosti  

---

# Tehnički opis

## Stroj igre

- **UPBGE (Blender Game Engine)**  
- **Blender** (3D modeli)  
- **Python** (logika igre)  

## Platforme

- HoloGame P (piramidalni hologram)  
- PC  
- mobilni uređaj za upravljanje  

## Sustavski zahtjevi

### Hardverski zahtjevi
- gaming računalo  
- hologramska piramida  
- mobilni uređaj  

### Programska oprema
- Ubuntu OS  
- web preglednik  

### Mrežna oprema
- lokalna mreža za povezivanje uređaja  

---

# Plan razvoja

## Ključne točke

![Gantogram](https://github.com/AILab-FOI/PRRI-HoloGameP2026/blob/main/Dokumentacija/Gantogram%20-%20PRRI.png)

| Tjedan | Aktivnost | Opis |
|---|---|---|
| 2-3 | Inicijalno planiranje projekta | Definiranje koncepta igre, analiza zahtjeva projekta i platforme (Pepper’s Ghost), raspodjela uloga u timu te izrada projektnog plana. |
| 3 | Prezentiranje i predaja projektnog plana | Prezentacija i predaja projektnog plana. |
| 3-4 | Analiza i prilagodba prototipa | Upoznavanje s postojećim prototipom iz repozitorija, analiza postojećih funkcionalnosti, definiranje potrebnih izmjena, izrada osnovnih scena, prilagodba i implementacija osnovnih mehanika te početno testiranje prikaza na piramidalnom zaslonu. |
| 3-11 | Testiranje i ispravljanje pogrešaka | Kontinuirano testiranje igre, identificiranje i ispravljanje bugova te optimizacija performansi tijekom razvoja. |
| 3-11 | Izrada GDD-a | Kontinuirano pisanje i nadopunjavanje Game Design Documenta (GDD). |
| 4-11 | Glavna implementacija | Razvoj i nadogradnja funkcionalnosti igre, implementacija dodatnih mehanika, upravljanja putem mobilnog uređaja te integracija svih komponenti sustava. |
| 4-11 | Dizajn (3D i UI/UX) | Izrada i prilagodba 3D modela, okruženja i vizualnog identiteta igre u steampunk stilu te dizajn korisničkog sučelja. |
| 8-11 | Zvuk i glazba | Izrada, odabir i implementacija zvučnih efekata i glazbe te njihovo usklađivanje s gameplayem. |
| 10-11 | Izrada prezentacije i priprema igrice za objavu | Dovršavanje GitHub repozitorija, finalizacija dokumentacije, izrada itch.io stranice i priprema završne prezentacije. |
| 12 | Prezentacija projekta | Predstavljanje igre, procesa razvoja i rezultata projekta. |

## Pregled proračuna

| Stavka | Procjena troška | Napomena |
|---|---|---|
| Softver | 0€ | Open source |
| Hardver | 0€ | Osiguran |
| Resursi | 0€ | Besplatni asseti |
| Ostalo | 0€ | - |

## Analiza rizika

| Rizik | Vjerojatnost | Utjecaj | Mjere ublažavanja |
|---|---|---|---|
| Nerazumijevanje ili složenost postojećeg koda | Srednja | Visok | Analiza i dokumentiranje postojećeg koda na početku projekta te konzultacije unutar tima. |
| Tehnički problemi s prikazom na piramidalnom zaslonu | Srednja | Visok | Rano testiranje prikaza na hologramskoj platformi i prilagodba scene za Pepper’s Ghost projekciju. |
| Kašnjenje u razvoju igre | Srednja | Visok | Redoviti timski sastanci, praćenje napretka i pravovremena raspodjela zadataka. |
| Nedostatak odgovarajućih 3D asseta | Niska | Srednji | Korištenje open-source asseta i AI generiranih resursa uz poštivanje licenci. |
| Tehnički problemi pri implementaciji u UPBGE i Pythonu | Srednja | Srednji | Istraživanje dokumentacije, testiranje prototipa u ranoj fazi i traženje alternativnih rješenja ako je potrebno. |
| Nedovoljna koordinacija unutar tima | Srednja | Visok | Jasna raspodjela uloga, redovita komunikacija i praćenje zadataka. |

---

# Marketing i monetizacija

## Marketinška strategija

- GitHub projekt  
- itch.io objava  
- prezentacija  
- demo video  

## Strategija monetizacije

> Ova igra nije razvijena s ciljem komercijalne monetizacije, već kao studentski projekt.

---

# Dodaci

## Reference

- steampunk igre  
- industrijska revolucija  
- platformer žanr  

## Izvori i licence

| Vrsta | Izvor | Licenca |
|---|---|---|
| 3D modeli | Open source | Free |
| Zvuk | Free libraries | Free |

## Rječnik

| Pojam | Definicija |
|---|---|
| GDD | Game Design Document |
| UI | User Interface |
| UX | User Experience |

---

# Dnevnik promjena

| Datum | Inačica | Promjena | Autor |
|---|---|---|---|
| 25.03.2026. | 0.1 | Početna verzija | Petra Knežević |
| 29.04.2026. | 0.2 | Dodan sadržaj GDD-a | Lorna Zbodulja |
| 05.05.2026. | 1.0 | Finalna verzija | Tim G1P2 |