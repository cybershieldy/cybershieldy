---
layout: post
title: "📡 SDR və GSM təhlükəsizliyi: Mobil rabitə siqnallarının real vaxt analizi | CASPER AI — Savaylov Emin"
date: 2026-12-27
lastmod: 2026-12-27
categories: [kibertəhlükəsizlik, wireless security, RF security, mobile security, hardware security, süni intellekt, proqramlaşdırma]
tags:
  - SDR
  - Software Defined Radio
  - PlutoSDR
  - ADALM-PLUTO
  - AD9363
  - RF Security
  - Radio Frequency
  - RF Signal Analysis
  - RF Monitoring
  - Spectrum Analysis
  - Wireless Security
  - GSM Security
  - GSM
  - UMTS
  - WCDMA
  - LTE
  - 4G Security
  - 5G Security
  - Mobile Security
  - Telecom Security
  - Cellular Security
  - RX Only
  - IQ Samples
  - FFT
  - dBFS
  - Android Security
  - Hardware Hacking
  - Hardware Security
  - Cyberdeck
  - IoT Security
  - radiotezlik təhlükəsizliyi
  - radio siqnalları
  - mobil rabitə təhlükəsizliyi
  - mobil şəbəkə təhlükəsizliyi
  - simsiz şəbəkə təhlükəsizliyi
  - kibertəhlükəsizlik
  - kiber təhlükəsizlik
  - kiber tehlukesizlik
  - kibertəhlükəsizlik Azərbaycan
  - kibertəhlükəsizlik Bakı
  - Azərbaycanda kibertəhlükəsizlik
  - kibertəhlükəsizlik kursu
  - kibertəhlükəsizlik kursları
  - kibertəhlükəsizlik dərsləri
  - kibertəhlükəsizlik təlimləri
  - kiber kurs
  - kiber dərs
  - hacker Azərbaycan
  - hacker kursu
  - hacking dərsləri
  - ethical hacking
  - ethical hacking Azerbaijan
  - cybersecurity Azerbaijan
  - cybersecurity Baku
  - cybersecurity training
  - IT kursları
  - IT təlimləri
  - IT kursları Bakı
  - Red Team
  - Blue Team
  - Purple Team
  - SOC
  - SIEM
  - SOAR
  - Cyber Defense
  - Linux
  - Kali Linux
  - Python
  - proqramlaşdırma kursu
  - proqramlaşdırma Azərbaycan
  - elektronika
  - robotexnika
  - süni intellekt
  - AI Cybersecurity
  - CASPER AI
  - CASPER AI RF Security Lab
  - CASPER AI Cyber Labs
  - CyberShieldy
  - CyberShieldy Academy
  - Savaylov Emin
  - Emin Savaylov
  - Azərbaycan
  - Bakı
  - Azerbaijan
  - Baku
description: "SDR, PlutoSDR, GSM və mobil rabitə təhlükəsizliyi: CASPER AI ilə radio siqnallarının və test zəngi aktivliyinin monitorinqi. Savaylov Eminin Azərbaycanda praktiki kibertəhlükəsizlik və IT təlimləri."
image: /assets/images/sdr-pluto.webp
permalink: /posts/casper-ai-sdr-gsm-mobile-security-savaylov-emin
canonical: https://cybershieldy.com/posts/casper-ai-sdr-gsm-mobile-security-savaylov-emin
---

# 📡 SDR, GSM və mobil rabitə təhlükəsizliyi — Görünməyən siqnallardan rəqəmsal kibermüdafiəyə

### 🤖 Artificial Intelligence × 📡 Software Defined Radio × 🛡️ Cybersecurity × 📱 Mobile Security

**Müəllif: Savaylov Emin (Emin Savaylov) — CASPER AI layihəsinin müəllifi və developer-i, kibertəhlükəsizlik mütəxəssisi, Red & Blue Team üzrə təlimçi, CASPER AI Cyber Labs və CyberShieldy Academy.**

Telefonumuz zəng çalanda ekranda sadəcə bir bildiriş görürük. Lakin bu sadə hadisənin arxasında radio dalğaları, antenalar, mobil şəbəkələr, rəqəmsal protokollar, autentifikasiya və mürəkkəb siqnal emalı prosesləri dayanır.

Bəs insan gözünün görə bilmədiyi radio aktivliyini proqram təminatı vasitəsilə müşahidə etmək mümkündürmü? Mobil cihazın zəng aktivliyi ilə radio mühitindəki dəyişikliklər arasında əlaqə necə araşdırıla bilər?

CASPER AI Cyber Labs çərçivəsində hazırladığım **CASPER AI RF Security Lab** layihəsində bu sualları SDR avadanlığı, proqramlaşdırma və kibertəhlükəsizlik monitorinqi ilə araşdırıram.

Layihənin fəlsəfəsi sadədir: **görünməyən radio hadisələrini görünən və analiz edilə bilən təhlükəsizlik məlumatlarına çevirmək.**

---

## 🎬 CASPER AI SDR Mobile Security — Real laboratoriya nümayişi

📲 **[Instagram Reels — Savaylov Emin | Mobil rabitənin görünməyən dünyası](https://www.instagram.com/reel/DhVePMjtbSW/?dmpr=enI1OXo2NnFybG1o)**

<iframe src="https://www.instagram.com/reel/DhVePMjtbSW/embed/" width="100%" height="700" style="border:none;overflow:hidden;border-radius:12px;max-width:540px;" loading="lazy" allowfullscreen title="Savaylov Emin — CASPER AI SDR, RF Security və mobil rabitə laboratoriyası"></iframe>

Laboratoriya nümayişində şəxsi mobil cihaz üzərində sınaq zəngi həyata keçirilir. SDR qəbuledicisi radio mühitindəki aktivliyi müşahidə edir, proqram təminatı isə qəbul olunan nümunələrdən nisbi siqnal gücünü hesablayır. Telefonun zəng vəziyyəti ayrıca cihaz məlumatı vasitəsilə müşahidə edilir.

Bu iki məlumat mənbəyinin əlaqələndirilməsi radio hadisəsi ilə cihazdakı test hadisəsini müqayisə etməyə imkan verir.

Burada zəngi qəbul edən cihaz mobil telefondur. SDR isə RF siqnalını qəbul edən avadanlıqdır. Bu nümayiş **telefon danışığının səsinin dinlənilməsi, şifrənin açılması, SMS məzmununun oxunması və ya başqa abonentin rabitəsinin ələ keçirilməsi** kimi təqdim edilmir.

---

## 🧠 SDR nədir? Software Defined Radio texnologiyası

SDR (Software Defined Radio) — proqram təminatı ilə müəyyən edilən radio sistemidir. Ənənəvi radio sistemlərində xüsusi elektron dövrələrin həyata keçirdiyi bir sıra funksiyalar SDR-də rəqəmsal siqnal emalı və proqram təminatı vasitəsilə yerinə yetirilə bilər.

SDR radio mühəndisliyi, spektr monitorinqi, telekommunikasiya, simsiz sistemlərin tədqiqi və hardware security istiqamətlərində istifadə olunur.

Sadələşdirilmiş qəbul prosesi belədir:

**Antena → RF qəbuledicisi → rəqəmsal I/Q nümunələri → siqnal emalı → monitorinq və analiz.**

Bu yanaşma radio spektrindəki dəyişiklikləri müşahidə etməyə, uyğun məlumatlardan tezlik spektrini hesablamağa və ölçmələri proqram interfeysində təqdim etməyə imkan verir.

---

## ⚙️ CASPER AI laboratoriyasının texnoloji arxitekturası

| Komponent | Layihədə rolu |
|---|---|
| ADALM-Pluto / PlutoSDR | RF siqnallarının qəbulu |
| AD9363 platforması | Radio siqnallarının rəqəmsallaşdırılması |
| Antena sistemi | Elektromaqnit dalğalarının qəbulu |
| Linux | SDR avadanlığı və proqram təminatının idarə edilməsi |
| IIO / libiio | Radio avadanlığı ilə məlumat mübadiləsi |
| Python | Məlumatların emalı və monitorinq məntiqi |
| Android test cihazı | Şəxsi mobil cihazda zəng hadisəsi |
| CASPER AI | Laboratoriya hadisələrinin vahid monitorinq konsepti |

Layihənin xüsusi mənbə kodu, daxili alqoritmləri, API açarları və server konfiqurasiyaları intellektual mülkiyyətin qorunması məqsədilə burada açıqlanmır.

---

## 📱 GSM, 3G, LTE və 5G arasında fərq nədir?

Mobil rabitə texnologiyaları bir-birindən fərqli nəsillərə, radio interfeyslərinə və təhlükəsizlik mexanizmlərinə malikdir.

| Texnologiya | Nəsil | Ümumi xüsusiyyət |
|---|---|---|
| GSM | 2G | Rəqəmsal mobil rabitə və klassik səs xidmətləri |
| UMTS / WCDMA | 3G | Mobil səs və məlumat xidmətləri |
| LTE | 4G | Paket əsaslı genişzolaqlı mobil kommunikasiya |
| 5G NR | 5G | Yeni nəsil radio interfeysi və geniş şəbəkə imkanları |

GSM təhlükəsizliyi mobil rabitə təhlükəsizliyi sahəsinin mühüm mövzularından biridir. Lakin bütün mobil radio siqnallarını GSM adlandırmaq texniki baxımdan düzgün deyil. CASPER AI layihəsində müşahidə olunan radio aktivliyinin standartını yalnız siqnal gücü göstəricisi əsasında müəyyənləşdirmək olmaz.

Mobil şəbəkədə radio siqnalının fiziki səviyyədə mövcudluğu həmin siqnalın məzmununun oxuna bilməsi anlamına gəlmir. Rabitənin təhlükəsizliyi istifadə edilən standartdan, autentifikasiya, şifrələmə və şəbəkə konfiqurasiyasından asılıdır.

---

## 📡 RX və TX nədir?

- **RX (Receive)** — radio siqnallarının qəbulu.
- **TX (Transmit)** — radio siqnallarının ötürülməsi.

Bu laboratoriya nümayişində SDR hissəsi **RX Only**, yəni yalnız qəbul konsepti əsasında istifadə edilir. SDR vasitəsilə efirə əlavə siqnal ötürülməsi nümayişin məqsədi deyil.

Telefonun normal mobil şəbəkə ilə əlaqəsi isə ayrıca prosesdir. RX Only rejimi SDR avadanlığının iş rejimini bildirir.

---

## 📊 I/Q məlumatları, FFT və dBFS nədir?

SDR qəbuledicisinin təqdim etdiyi I/Q nümunələri rəqəmsal siqnal emalı üçün əsas məlumat formalarından biridir. I (In-phase) və Q (Quadrature) komponentləri siqnalın amplitudası və fazası haqqında informasiya daşıya bilər.

FFT (Fast Fourier Transform) zaman domenindəki nümunələrin tezlik komponentlərini təhlil etmək üçün istifadə edilir. Bu üsulla spektr və waterfall tipli vizuallaşdırmalar yaratmaq mümkündür.

CASPER AI prototipində qəbul olunan siqnalın nisbi gücü **dBFS (decibels relative to full scale)** göstəricisi ilə müşahidə olunur. Bu göstərici rəqəmsal sistemin maksimum səviyyəsinə nisbəti ifadə edir. Kalibrasiya olmadan dBFS-i mütləq RF gücü vahidi olan dBm ilə eyniləşdirmək düzgün deyil.

Siqnal gücünün dəyişməsi radio aktivliyi haqqında məlumat verir, lakin təkbaşına həmin hadisənin mənbəyini, protokolunu, abonentini və ya məzmununu etibarlı şəkildə müəyyən etmir.

---

## 🤖 CASPER AI — Radio hadisəsindən təhlükəsizlik telemetriyasına

CASPER AI — Savaylov Emin tərəfindən inkişaf etdirilən kibertəhlükəsizlik, proqramlaşdırma, hardware, süni intellekt və robotexnika layihələri ekosistemidir.

RF Security Lab konseptində fiziki radio mühitində müşahidə edilən dəyişikliklər və şəxsi test cihazından əldə olunan hadisə məlumatları ayrı-ayrılıqda qiymətləndirilir.

Gələcək inkişaf istiqamətlərinə aşağıdakılar daxildir:

- RF telemetriyasının zaman üzrə vizuallaşdırılması;
- normal və qeyri-adi radio aktivliyinin müqayisəsi;
- sensor məlumatlarının korrelyasiyası;
- SIEM və SOC monitorinq sistemlərinə inteqrasiya;
- təhlükəsizlik bildirişləri və avtomatlaşdırılmış hesabatlar;
- müdafiə yönümlü AI analitika konseptləri.

Bunlar inkişaf istiqamətləridir; prototipin bütün radio təhlükələrini avtomatik müəyyən etməsi iddia edilmir.

---

## 🔴🔵 SDR Red Team və Blue Team sahəsində niyə vacibdir?

**Red Team və Ethical Hacking:** səlahiyyətli laboratoriya mühitində simsiz kommunikasiya sistemlərinin təhlükəsizlik səthini, protokol xüsusiyyətlərini və hardware risklərini araşdırmaq.

**Blue Team və Cyber Defense:** radio mühitinin müşahidəsi, telemetriyanın qeydə alınması, hadisələrin kontekstləşdirilməsi və müdafiə proseslərinin təkmilləşdirilməsi.

**Purple Team:** tədqiqat nəticələrindən müdafiə sistemlərinin inkişafında istifadə etmək, sınaqları ölçülə bilən təhlükəsizlik nəticələrinə çevirmək.

Kibertəhlükəsizlik yalnız kompüterlər, veb tətbiqlər və internet şəbəkələrindən ibarət deyil. Mobil rabitə, IoT cihazları, simsiz sensorlar, elektron sistemlər və onların fiziki kommunikasiya interfeysləri də müasir təhlükəsizlik mənzərəsinin hissəsidir.

---

## 🇦🇿 Azərbaycanda kibertəhlükəsizlik kursları və praktiki IT təlimləri

CyberShieldy Academy və CASPER AI Cyber Labs çərçivəsində məqsəd kibertəhlükəsizliklə yanaşı proqramlaşdırma, elektronika və mühəndislik düşüncəsini praktiki laboratoriyalar vasitəsilə inkişaf etdirməkdir.

| Tədris istiqaməti | Əsas mövzular |
|---|---|
| Kibertəhlükəsizlik | Şəbəkələr, təhlükəsizlik anlayışları, laboratoriya təcrübəsi |
| Ethical Hacking / Red Team | İcazəli pentest və təhlükəsizlik sınaqları |
| Blue Team | Hadisə monitorinqi, SOC, SIEM və müdafiə |
| Wireless & RF Security | Radio tezlikləri, simsiz şəbəkələr və SDR konseptləri |
| Mobile Security | Android və mobil kommunikasiya təhlükəsizliyi |
| Hardware Security | Elektron cihazların və embedded sistemlərin təhlükəsizliyi |
| Linux və proqramlaşdırma | Python, sistem idarəetməsi və avtomatlaşdırma |
| Süni intellekt və robotexnika | Sensorlar, AI analitika və praktiki layihələr |

Azərbaycanda kibertəhlükəsizlik kursu, Bakıda IT təlimləri, Ethical Hacking dərsləri, Red Team və Blue Team üzrə praktiki biliklər, proqramlaşdırma və texnologiya layihələri ilə maraqlanan şəxslər üçün:

🌐 **[CyberShieldy.com — Kibertəhlükəsizlik və IT təlimləri](https://cybershieldy.com)**

---

## ❓ Tez-tez verilən suallar — SDR və mobil rabitə təhlükəsizliyi

### SDR nədir?

Radio siqnallarının qəbulu və müəyyən emal funksiyalarının proqram təminatı vasitəsilə həyata keçirilməsinə imkan verən radio texnologiyasıdır.

### SDR telefon zənginin aktivliyini müşahidə edə bilərmi?

Uyğun radio avadanlığı radio mühitindəki aktivliyi müşahidə edə bilər. Konkret zəng hadisəsi ilə etibarlı əlaqə qurmaq üçün əlavə kontekst və səlahiyyətli test cihazından alınan məlumat lazımdır.

### SDR radio siqnalını qəbul edirsə, danışığın səsini də dinləyirmi?

Xeyr. Radio siqnalının qəbulu ilə danışıq məzmununun əldə edilməsi eyni anlayış deyil. Bu laboratoriya nümayişində səs məzmununun dekodlanması göstərilmir.

### SDR ilə GSM, LTE və 5G təhlükəsizliyi öyrənmək olarmı?

Bəli, SDR radio interfeysləri və siqnal emalı üzrə tədrisdə faydalı ola bilər. Hər standartın təhlili uyğun avadanlıq, proqram təminatı və qanuni laboratoriya şəraiti tələb edir.

### RX Only nə deməkdir?

SDR-nin yalnız radio siqnallarını qəbul etməsi, həmin sınaqda SDR üzərindən radio ötürülməməsi deməkdir.

### CASPER AI layihəsinin müəllifi kimdir?

CASPER AI layihəsinin müəllifi və developer-i Savaylov Emindir (Emin Savaylov).

### Azərbaycanda kibertəhlükəsizlik və IT təlimləri haqqında haradan məlumat almaq olar?

CyberShieldy.com saytında kibertəhlükəsizlik, proqramlaşdırma, laboratoriya layihələri və tədris istiqamətləri haqqında məlumat əldə edə bilərsiniz.

---

## 👨‍💻 Müəllif haqqında — Savaylov Emin | Emin Savaylov

- 🤖 CASPER AI Creator & Developer
- 🛡️ Kibertəhlükəsizlik mütəxəssisi / Cybersecurity Specialist
- 🔴🔵 Red & Blue Team üzrə təlimçi
- 📡 RF, SDR & Wireless Security Research
- 📱 Mobile & Telecom Security
- 💻 Software Development & Programming
- ⚙️ Hardware, IoT & Robotics
- 🧠 Artificial Intelligence & Cybersecurity
- 🧪 CASPER AI Cyber Labs
- 🎓 CyberShieldy Academy
- 🇦🇿 Bakı, Azərbaycan

**Məqsədim Azərbaycanda müasir kibertəhlükəsizlik, IT təhsili, proqramlaşdırma, süni intellekt və elektronika istiqamətlərinin praktiki tədqiqat və təlim ekosistemində inkişafına töhfə verməkdir.**

---

## 🔗 Oxşar məqalələr — CyberShieldy

- [CASPER AI — RF Signal Detection, 433 MHz, ESP32 və CC1101](https://cybershieldy.com/posts/casper-ai-rf-signal-detection-433mhz-wireless-security)
- [SIM Card Hacking, LTE/5G Security və CASPER AI](https://cybershieldy.com/posts/casper-ai-sim-card-hacking-mobile-security-5g)
- [CASPER AI — Wireless Security Lab](https://cybershieldy.com/posts/casper-ai-wireless-hacking-tools-pentest)
- [CASPER AI — RFID Card Cloning, Chameleon Ultra və RFID Security](https://cybershieldy.com/posts/casper-ai-rfid-card-cloning-chameleon-ultra-security)
- [CASPER AI — Pentest və Cybersecurity Robot](https://cybershieldy.com/posts/casper-ai-pentest-cybersecurity-robot)
- [EMG əzələ sensoru, ESP32 və CASPER AI](https://cybershieldy.com/posts/emg-ezele-sensoru-telefon-casper-ai-kibertehlukesizlik-robotexnika)
- [CASPER AI — Rogue AP Detection](https://cybershieldy.com/posts/casper-ai-wifi-security-rogue-ap-detection)
- [Red Team və Blue Team fərqləri](https://cybershieldy.com/posts/red-team-vs-blue-team)
- [SIEM nədir?](https://cybershieldy.com/posts/siem-nedir)

---

## ⚖️ Etik laboratoriya prinsipləri

Bu material tədris, maarifləndirmə və müdafiə yönümlü tədqiqat məqsədilə hazırlanıb. Nümayiş şəxsi test cihazı üzərində həyata keçirilən zəng hadisəsi və radio mühitinin passiv müşahidəsi ilə məhdudlaşır.

Başqa şəxslərin məxfi danışıqlarının dinlənilməsi, mesaj məzmununun oxunması, icazəsiz məlumat ələ keçirilməsi və rabitə sistemlərinə müdaxilə bu layihənin məqsədi deyil. Radio avadanlıqlarından istifadə zamanı müvafiq icazələr və yerli hüquqi tələblər nəzərə alınmalıdır.

---

## 🚀 Nəticə — Beyond Traditional Cybersecurity

Kibertəhlükəsizliyin gələcəyi yalnız proqram təminatından ibarət deyil. Radio tezlikləri, elektronika, mobil kommunikasiya, embedded sistemlər, şəbəkələr və süni intellekt bir-biri ilə əlaqəli texnoloji sahələrdir.

CASPER AI RF Security Lab bu istiqamətləri vahid praktiki tədqiqat konseptində birləşdirir.

**Görünməyən siqnalları görünən təhlükəsizlik məlumatlarına çevir.**

**Radio Frequency + SDR + Hardware + Software + AI + Cybersecurity**

**CASPER AI — Beyond Traditional Cybersecurity.**

**Research. Develop. Analyze. Detect. Defend.**

🤖 **Created & Developed by Savaylov Emin**

📡 RF Security | 🔴 Red Team | 🔵 Blue Team | 📱 Mobile Security | 🧠 AI

🇦🇿 **CyberShieldy — Azerbaijan**

🎬 **[CASPER AI SDR laboratoriya videosunu izlə](https://www.instagram.com/reel/DhVePMjtbSW/?dmpr=enI1OXo2NnFybG1o)**

🌐 **[CyberShieldy — Azərbaycanda kibertəhlükəsizlik, IT kursları və praktiki texnologiya təlimləri](https://cybershieldy.com)**

---

{% include cyber-popup.html %}
