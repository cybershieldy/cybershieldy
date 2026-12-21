---
layout: post
title: "📡 RF Signal Detection: 433 MHz, ESP32, CC1101 və CASPER AI | Radio Frequency Security və Kibertəhlükəsizlik Azərbaycan"
date: 2026-12-21 08:37:00 +0400
lastmod: 2026-12-21 08:37:00 +0400
categories: [kibertəhlükəsizlik, wireless security, RF security, hardware hacking, süni intellekt, robotexnika, proqramlaşdırma]
tags:
  - RF
  - Radio Frequency
  - RF Security
  - RF Signal Detection
  - RF Signal Monitoring
  - RF Signal Analysis
  - Radio Frequency Security
  - Radio Frequency Analysis
  - Radio Frequency Engineering
  - RF Cybersecurity
  - RF Hacking
  - Radio Hacking
  - Wireless Hacking
  - Wireless Security
  - Wireless Penetration Testing
  - Sub-GHz
  - Sub-GHz Security
  - 433 MHz
  - 433 MHz Security
  - 433 MHz RF Remote
  - 433.92 MHz
  - 315 MHz
  - 868 MHz
  - 915 MHz
  - RF Receiver
  - RF Transmitter
  - RF Transceiver
  - Radio Spectrum
  - Spectrum Monitoring
  - Spectrum Analysis
  - Electromagnetic Waves
  - elektromaqnit dalğaları
  - radio dalğaları
  - radio tezliyi
  - radiotezlik
  - radio tezlikləri
  - radio siqnalları
  - RF siqnal aşkarlanması
  - RF siqnal analizi
  - RF monitorinq
  - radiotezlik təhlükəsizliyi
  - simsiz kommunikasiya
  - simsiz şəbəkə təhlükəsizliyi
  - pult təhlükəsizliyi
  - avtomatik qapı təhlükəsizliyi
  - Remote Control Security
  - Fixed Code
  - Rolling Code
  - Replay Attack
  - RF Interference
  - RF Jamming
  - ASK
  - OOK
  - FSK
  - RSSI
  - SDR
  - Software Defined Radio
  - CC1101
  - ESP32
  - ESP32-S3
  - YK04
  - Arduino
  - Hardware Hacking
  - Hardware Security
  - Embedded Systems
  - Embedded Security
  - Cyberdeck
  - IoT
  - IoT Security
  - Physical Security
  - Access Control Security
  - Security Monitoring
  - Sensor Fusion
  - Event Correlation
  - kibertəhlükəsizlik
  - kiber təhlükəsizlik
  - kiber tehlukesizlik
  - kibertəhlükəsizlik Azərbaycan
  - kibertəhlükəsizlik Bakı
  - Azərbaycanda kibertəhlükəsizlik
  - kibertəhlükəsizlik kursu
  - kibertəhlükəsizlik dərsləri
  - kibertəhlükəsizlik təlimləri
  - kiber dərs
  - kiber kurs
  - hacker
  - hacker dərsləri
  - hacker kursu
  - hacker Azərbaycan
  - hacker Bakı
  - hacking dərsləri
  - ethical hacking
  - ethical hacking Azərbaycan
  - ethical hacking Azerbaijan
  - cybersecurity
  - cybersecurity Azerbaijan
  - cybersecurity Baku
  - cybersecurity training
  - penetration testing
  - pentest Azərbaycan
  - Red Team
  - Blue Team
  - Purple Team
  - SOC
  - SIEM
  - SOAR
  - Cyber Defense
  - Incident Response
  - Wazuh
  - Splunk
  - n8n
  - Linux
  - Kali Linux
  - Android
  - Termux
  - Python
  - Python Azərbaycan
  - C++
  - Firmware
  - proqramlaşdırma
  - proqramlaşdırma Azərbaycan
  - proqramlaşdırma dərsləri
  - coding
  - coding Azərbaycan
  - web development
  - API Security
  - elektronika
  - mikrokontroller
  - robotexnika
  - robotexnika Azərbaycan
  - robotexnika Bakı
  - Robotics
  - Robotics Azerbaijan
  - Artificial Intelligence
  - AI
  - AI Cybersecurity
  - süni intellekt
  - süni intellekt Azərbaycan
  - AI Cyber Labs
  - CASPER AI
  - CASPER AI RF Security Monitor
  - CASPER AI Cyber Labs
  - CyberShieldy
  - CyberShieldy Academy
  - Savaylov Emin
  - Emin Savaylov
  - Azərbaycan
  - Azerbaijan
  - Bakı
  - Baku
description: "RF siqnalları, 433 MHz pultların təhlükəsizliyi, ESP32-S3, CC1101 və CASPER AI ilə radiotezlik monitorinqi. Savaylov Eminin praktiki wireless security və kibertəhlükəsizlik laboratoriyası."
image: /assets/images/rf-security.webp
permalink: /posts/casper-ai-rf-signal-detection-433mhz-wireless-security
canonical: https://cybershieldy.com/posts/casper-ai-rf-signal-detection-433mhz-wireless-security
---

# 📡 RF Signal Detection, 433 MHz və CASPER AI: Görünməyən radio siqnallarının kibertəhlükəsizlik dünyası

### 🤖 Artificial Intelligence × 📡 Radio Frequency Security × 💻 Hardware Hacking × 🔴🔵🟣 Red, Blue & Purple Team

**Müəllif: Savaylov Emin — CASPER AI layihəsinin müəllifi və developer-i, kibertəhlükəsizlik mütəxəssisi, Red Team, Blue Team və Purple Team istiqamətləri üzrə təlimçi, CyberShieldy Academy.**

Bir düyməni basırıq və qaraj qapısı açılır. Digər düymə ilə işıqlandırmanı idarə edirik. Simsiz sensorlar təhlükəsizlik sisteminə məlumat göndərir. Ağıllı ev cihazları bir-biri ilə fiziki naqillər olmadan kommunikasiya qurur.

Bütün bu proseslərin arxasında gözlə görünməyən, lakin texniki vasitələrlə müşahidə edilə bilən elektromaqnit dalğaları dayanır.

Radio tezlikli kommunikasiya bizim gündəlik həyatımızın ayrılmaz hissəsidir. Lakin simsiz sistemlərin rahatlığı ilə yanaşı, təhlükəsizlik məsələləri də meydana çıxır.

**Bəs pultun düyməsini basdığımız anda əslində nə baş verir? Radio siqnalı necə yaranır, necə ötürülür və kibermüdafiə sistemi onu necə aşkarlaya bilər?**

CyberShieldy AI Cyber Labs çərçivəsində hazırladığım **CASPER AI RF Security Monitor** layihəsində bu sualları real hardware, proqram təminatı və təhlükəsizlik monitorinqi vasitəsilə araşdırıram.

Məqsəd sadəcə radio siqnalını qəbul etmək deyil. Məqsəd görünməyən fiziki hadisəni rəqəmsal təhlükəsizlik məlumatına çevirmək, onu analiz etmək və monitorinq sistemində müşahidə etməkdir.

---

## 🎥 CASPER AI — 433 MHz RF Signal Detection laboratoriyası

📲 **[Instagram Reels — Savaylov Emin | CASPER AI RF Security Monitor](https://www.instagram.com/reel/DgxbSrFtBJ_/?fqnt=OXdpbWo2NGt3ODF0)**

<iframe src="https://www.instagram.com/reel/DgxbSrFtBJ_/embed/" width="100%" height="700" style="border:none;overflow:hidden;border-radius:12px;max-width:540px;" loading="lazy" allowfullscreen title="Savaylov Emin — CASPER AI RF Security Monitor, 433 MHz radio siqnallarının aşkarlanması"></iframe>

Laboratoriya nümayişində test pultunun düyməsini basdığım zaman yaranan RF hadisəsi CASPER AI sisteminin sensor hissəsi tərəfindən aşkarlanır və proqram təminatında müşahidə edilir.

Sadə görünən bu əməliyyat radioelektronika, mikrokontroller proqramlaşdırması, rəqəmsal məlumatların emalı və kibertəhlükəsizlik konseptlərinin birləşməsidir.

Laboratoriyada əsas diqqət **433 MHz sinfinə aid RF siqnalının aşkarlanması və hadisə kimi qeydə alınması** üzərindədir. Siqnalın aşkar edilməsi onun avtomatik olaraq zərərli fəaliyyət kimi təsnif olunması və ya hər hansı giriş sisteminin komprometasiya edilməsi demək deyil.

**Layihənin intellektual mülkiyyətini qorumaq məqsədilə daxili mənbə kodları, xüsusi alqoritmlər, şəbəkə konfiqurasiyaları, API açarları və CASPER AI inteqrasiya mexanizmlərinin texniki implementasiyası ictimaiyyətə açıqlanmır.**

---

## 🧠 RF nədir? Radio Frequency texnologiyası necə işləyir?

RF — Radio Frequency — radio tezliyi deməkdir. Elektromaqnit sahəsinin periodik dəyişməsindən yaranan radio dalğaları antenalar vasitəsilə ötürülə və qəbul edilə bilər.

Tezlik bir saniyədə baş verən rəqslərin sayını ifadə edir və hers (Hz) ilə ölçülür.

| Ölçü vahidi | Mənası |
|---|---:|
| 1 Hz | Saniyədə 1 rəqs |
| 1 kHz | 1 000 Hz |
| 1 MHz | 1 000 000 Hz |
| 1 GHz | 1 000 000 000 Hz |

433 MHz tezliyi saniyədə təxminən 433 milyon rəqs deməkdir. Bu, saniyədə 433 milyon məlumat bitinin ötürülməsi demək deyil: daşıyıcı tezliyi və məlumat ötürmə sürəti fərqli anlayışlardır.

Radio kommunikasiya sistemində ötürücü məlumatı elektromaqnit dalğası vasitəsilə göndərir. Qəbuledici həmin dalğanın uyğun xüsusiyyətlərini elektrik siqnalına çevirir və məlumatı şərh etməyə çalışır.

Tipik RF sistemində aşağıdakı komponentlər mövcuddur:

- Radioötürücü (RF Transmitter);
- Radioqəbuledici (RF Receiver);
- Antena və RF dövrəsi;
- Daşıyıcı tezliyini formalaşdıran elektronika;
- Modulyasiya və demodulyasiya mexanizmləri;
- Mikrokontroller və firmware;
- Kommunikasiya protokolu;
- Tətbiq və təhlükəsizlik məntiqi.

RF texnologiyasının işləməsi internet bağlantısının olmasını tələb etmir. Məsələn, adi simsiz pult lokal radio əlaqəsi vasitəsilə uyğun qəbulediciyə siqnal ötürə bilər.

---

## 🌊 Elektromaqnit dalğaları, tezlik və dalğa uzunluğu

Radio dalğalarının fiziki xüsusiyyətlərini anlamaq düzgün antena seçimi, simsiz sistemlərin layihələndirilməsi və təhlükəsizlik tədqiqatları üçün vacibdir.

Dalğa uzunluğu tezliklə tərs mütənasibdir:

**λ = c / f**

Burada λ dalğa uzunluğu, c boşluqda işıq sürəti (təxminən 300 000 000 m/s), f isə hers ilə ifadə olunan tezlikdir.

| Tezlik | Boşluqda təxmini dalğa uzunluğu |
|---|---:|
| 315 MHz | 95 sm |
| 433 MHz | 69 sm |
| 868 MHz | 35 sm |
| 915 MHz | 33 sm |
| 2.4 GHz | 12.5 sm |
| 5 GHz | 6 sm |

Ətraf mühit, antenanın konstruksiyası, ötürmə gücü, qəbuledicinin həssaslığı, maneələr və radio səs-küyü real əlaqə məsafəsinə təsir edir.

Aşağı tezlik müəyyən şəraitdə maneələri keçmək və daha geniş əhatə yaratmaq baxımından üstünlük verə bilər. Lakin təkcə tezliyə əsasən məsafə barədə qəti nəticə çıxarmaq düzgün deyil.

---

## 📻 Radio tezlik spektri — LF, HF, VHF, UHF və SHF

Radiotezlik spektri müxtəlif diapazonlara bölünür. Hər diapazon fərqli mühəndislik xüsusiyyətlərinə və tətbiqlərə malikdir.

| Kateqoriya | Tezlik intervalı | Tətbiqlərə nümunələr |
|---|---|---|
| VLF | 3–30 kHz | Xüsusi uzun dalğalı rabitə |
| LF | 30–300 kHz | Naviqasiya, bəzi RFID sistemləri |
| MF | 300 kHz–3 MHz | AM radio yayımı |
| HF | 3–30 MHz | Qısa dalğa rabitəsi, 13.56 MHz RFID/NFC |
| VHF | 30–300 MHz | FM radio, müxtəlif radiokommunikasiya xidmətləri |
| UHF | 300 MHz–3 GHz | Sub-GHz pultlar, IoT, Bluetooth, 2.4 GHz Wi-Fi |
| SHF | 3–30 GHz | 5/6 GHz Wi-Fi, mikrodalğalı rabitə |
| EHF | 30–300 GHz | Millimetr dalğa sistemləri |

**Sub-GHz** dedikdə 1 GHz-dən aşağı radio tezlikləri nəzərdə tutulur. Bu termin ayrıca vahid kommunikasiya protokolu deyil.

Tezliklərin istifadə şərtləri ölkəyə, tezlik bölgüsünə, cihaz növünə və texniki məhdudiyyətlərə görə dəyişir. Cihazın müəyyən diapazonu dəstəkləməsi həmin diapazonda istənilən ötürməyə icazə verilməsi demək deyil.

---

## 📡 315 MHz, 433 MHz, 868 MHz və 915 MHz nədir?

Simsiz sensorlar, uzaqdan idarəetmə sistemləri və müxtəlif aşağı güclü cihazlar fərqli Sub-GHz tezliklərindən istifadə edə bilir.

| Tezlik | Tipik istifadə nümunələri |
|---|---|
| 315 MHz | Bəzi regionlarda pultlar və simsiz idarəetmə sistemləri |
| 433 MHz / 433.92 MHz | Müxtəlif pultlar, hava stansiyaları, sensorlar və sadə simsiz cihazlar |
| 868 MHz | Bəzi regional IoT, telemetriya və LPWAN tətbiqləri |
| 915 MHz | Bəzi regional IoT, telemetriya və sənaye tətbiqləri |
| 2.4 GHz | Wi-Fi, Bluetooth, BLE və uyğun IoT texnologiyaları |

433.92 MHz bir çox qısa məsafəli RF sistemində istifadə edilən nominal daşıyıcı tezlik nümunəsidir.

Lakin **eyni tezlikdə işləmək eyni protokoldan istifadə etmək demək deyil.** Bir neçə fərqli cihaz eyni tezlik diapazonunda işləyə, amma tamamilə fərqli məlumat formatına, modulyasiyaya və autentifikasiya mexanizminə malik ola bilər.

Bütün avtomobil pultlarının, qaraj qapılarının və ağıllı ev sistemlərinin 433 MHz-də işlədiyini düşünmək düzgün deyil. Model və region fərqləri nəzərə alınmalıdır.

---

## 🔘 433 MHz RF pultunun düyməsini basdıqda nə baş verir?

Uzaqdan idarəetmə pultu adətən batareya, düymələr, idarəedici elektronika, radioötürücü və antenadan ibarətdir.

Normal istifadə zamanı pultun elektron sxemi düymə hadisəsini radio kommunikasiya üçün uyğun siqnala çevirir. Qəbuledici isə həmin siqnalın öz sistemi üçün nəzərdə tutulub-tutulmadığını yoxlayır.

Bu əlaqədə üç ayrı mərhələni fərqləndirmək vacibdir:

1. **Signal Detection:** Ətrafda uyğun RF aktivliyinin hiss edilməsi.
2. **Signal Reception / Decoding:** Dəstəklənən siqnalın qəbul edilməsi və mümkün məlumat formatının anlaşılması.
3. **Authentication / Action:** Qəbuledicinin məlumatı yoxlaması və icazəli əməliyyat barədə qərar verməsi.

CASPER AI nümayişimizdə test pultunun aktivləşdirilməsi RF sensorunda hadisə yaradır. Proqram təminatının vəzifəsi həmin hadisəni istifadəçiyə görünən monitorinq məlumatına çevirməkdir.

Bu yanaşma radio mühitində baş verən aktivliyin müşahidəsində ilk addımdır. Sadə RF sensoru siqnalın həqiqi mənbəyini, pultun sahibini və ya verilən əmrin məzmununu mütləq müəyyən edə bilməz.

---

## 🧬 Modulyasiya nədir? ASK, OOK, FSK və GFSK

Radio dalğası üzərində məlumatın daşınması üçün onun müəyyən parametrləri dəyişdirilir. Bu proses modulyasiya adlanır.

| Modulyasiya | Ümumi prinsip |
|---|---|
| ASK — Amplitude Shift Keying | Daşıyıcının amplitudası məlumatı ifadə etmək üçün dəyişir |
| OOK — On-Off Keying | ASK-nın xüsusi forması; daşıyıcı müəyyən müddətlərdə aktiv və qeyri-aktiv olur |
| FSK — Frequency Shift Keying | Rəqəmsal simvollar müxtəlif tezliklərlə ifadə edilir |
| GFSK — Gaussian FSK | Tezlik keçidləri filtrlənərək daha hamar formalaşdırılır |
| PSK — Phase Shift Keying | Məlumat dalğanın fazasının dəyişməsi ilə daşınır |

Modulyasiya üsulu siqnalın fiziki ötürülmə qaydasını müəyyən edir. Şifrələmə isə məlumatın məxfiliyinin qorunması ilə əlaqəli ayrı mexanizmdir.

OOK və ya FSK istifadəsi öz-özlüyündə sistemin təhlükəsiz və ya təhlükəsiz olmayan sistem olduğunu sübut etmir. Təhlükəsizlik autentifikasiya, açarların qorunması, protokolun dizaynı və sistemin implementasiyasından asılıdır.

---

## 🔬 RF siqnal analizində əsas texniki anlayışlar

| Termin | İzahı |
|---|---|
| Carrier Frequency | Daşıyıcı tezliyi |
| Bandwidth | Siqnalın əhatə etdiyi tezlik zolağı |
| RSSI | Qəbul edilən siqnal gücünün göstəricisi |
| dBm | 1 millivat istinadına əsaslanan loqarifmik güc vahidi |
| Noise Floor | Qəbuledicinin müşahidə etdiyi fon səs-küyü səviyyəsi |
| SNR | Siqnalın səs-küyə nisbəti |
| Sensitivity | Müəyyən şərtlərdə zəif siqnalları qəbul edə bilmə qabiliyyəti |
| Selectivity | Arzuolunan siqnalları yaxın tezliklərdəki siqnallardan ayırma qabiliyyəti |
| Symbol Rate | Saniyədə ötürülən simvolların sayı |
| Bit Rate | Saniyədə ötürülən bitlərin sayı |
| Packet | Müəyyən struktura malik məlumat vahidi |
| CRC | Təsadüfi məlumat xətalarını aşkarlamaq üçün yoxlama mexanizmi |

RSSI metadatası RF monitorinqində faydalı ola bilər. Məsələn, uyğun şəraitdə qəbul edilən siqnal gücünün zaman üzrə dəyişməsini müşahidə etmək mümkündür.

Lakin RSSI təkbaşına dəqiq məsafə, mənbənin kimliyi və hücumun mövcudluğu barədə etibarlı sübut deyil. Divarlar, antena istiqaməti, çoxşüalı yayılma və ötürücü gücü nəticəyə təsir edə bilər.

CRC də kriptoqrafik autentifikasiya deyil: məlumatın ötürülmə zamanı dəyişib-dəyişmədiyini müəyyən etməyə kömək etsə də, siqnalın etibarlı şəxs tərəfindən yaradıldığını özlüyündə sübut etmir.

---

## ⚙️ CC1101 nədir? Sub-GHz RF transceiver

CC1101 Texas Instruments tərəfindən hazırlanmış, 1 GHz-dən aşağı müəyyən tezlik diapazonlarında işləyən radio qəbul-ötürmə çipidir.

İstehsalçı texniki sənədlərində çip üçün aşağıdakı ümumi imkanlar göstərilir:

- 300–348 MHz, 387–464 MHz və 779–928 MHz iş diapazonları;
- ASK/OOK, FSK, GFSK və digər dəstəklənən modulyasiya variantları;
- Qəbul edilmiş RF siqnalının güc göstəricisi (RSSI);
- Paket əsaslı simsiz kommunikasiya imkanları;
- SPI vasitəsilə mikrokontrollerlə idarəetmə;
- Aşağı enerji sərfiyyatına uyğun simsiz tətbiqlər.

Fiziki modulun antenası və RF sxemi konkret tezlik diapazonuna uyğun olmalıdır. Çipin bütün texniki diapazonlarını bir modulun eyni keyfiyyətdə dəstəklədiyini düşünmək olmaz.

CC1101 genişzolaqlı SDR qəbuledicisinin tam alternativi deyil. Onun gücü dəstəklənən Sub-GHz diapazonlarında konfiqurasiya oluna bilən radio əlaqəsi yaratmaq və xüsusi embedded tətbiqlərlə inteqrasiya edilməkdir.

CASPER AI layihəsinin RF istiqamətində CC1101 və digər uyğun qəbuledicilər radiotezlikli sensor konseptlərinin inkişafı üçün istifadə olunur.

---

## 🖥️ ESP32-S3, YK04 və embedded security

ESP32-S3 mikrokontroller platforması proqramlaşdırıla bilən sensor sistemləri, IoT, robotexnika və embedded layihələr üçün istifadə edilir.

ESP32-S3 daxili 2.4 GHz Wi-Fi və Bluetooth LE texnologiyalarını dəstəkləyir. Lakin bu xüsusiyyətlər onun əlavə RF avadanlığı olmadan 433 MHz pultları qəbul edə bilməsi demək deyil.

433 MHz monitorinqi üçün uyğun xarici RF qəbuledicisi və ya transceiver istifadə oluna bilər.

CASPER AI RF laboratoriyasında araşdırılan komponentlər:

| Komponent | Layihədə nəzərdə tutulan rol |
|---|---|
| 433 MHz test pultu | Nəzarət olunan RF hadisəsinin yaradılması |
| YK04 | Uyğun RF pult hadisələrinin qəbul edilməsi |
| CC1101 | Konfiqurasiya olunan Sub-GHz RF tədqiqatları |
| ESP32-S3 | Sensor məlumatlarının idarə edilməsi və rəqəmsal emalı |
| Firmware | Sensor və kommunikasiya məntiqinin işləməsi |
| Android / Termux | Mobil proqram və laboratoriya servis mühiti |
| Python və Flask | Hadisələrin proqram səviyyəsində müşahidəsi və API konsepti |
| CASPER AI | Sensor hadisələrinin vahid monitorinq sistemində göstərilməsi |

YK04 kimi sadə RF qəbulediciləri uyğun pult siqnalları ilə işləmək üçün nəzərdə tutula bilər. Onlar universal spektr analizatoru deyil. Müxtəlif RF komponentlərinin imkanları və məhdudiyyətləri ayrı-ayrılıqda qiymətləndirilməlidir.

---

## 📻 SDR — Software Defined Radio nədir?

Software Defined Radio radio sistemlərinin bəzi funksiyalarını proqram təminatı vasitəsilə həyata keçirməyə imkan verən texnologiya istiqamətidir.

Uyğun SDR avadanlığı tezlik spektrinin müşahidəsi, siqnalın xarakteristikalarının təhlili, zaman və tezlik sahəsində vizuallaşdırma, radioelektronika təhsili və simsiz sistemlərin diaqnostikası üçün istifadə oluna bilər.

| Alət kateqoriyası | Əsas istiqamət |
|---|---|
| Sadə RF qəbuledicisi | Uyğun siqnalların və hadisələrin aşkarlanması |
| CC1101 | Dəstəklənən Sub-GHz rabitə və embedded inteqrasiya |
| SDR | Dəstəklənən diapazonda proqram əsaslı genişzolaqlı müşahidə |
| Spektr analizatoru | Tezlik sahəsində siqnal gücünün ölçülməsi və diaqnostika |

SDR cihazının imkanları onun tezlik diapazonundan, ani bant genişliyindən, nümunələmə imkanlarından, antenadan və proqram təminatından asılıdır.

CASPER AI ekosistemində SDR istiqaməti RF mühitinin daha geniş müşahidəsi və gələcək tədqiqatların inkişafı üçün perspektivli sahələrdən biridir. Reels-də göstərilən 433 MHz hadisə aşkarlanması bütün spektrin SDR vasitəsilə analiz edilməsi kimi təqdim edilmir.

---

## 🤖 CASPER AI RF Security Monitor — layihənin konsepti

**CASPER AI mənim — Savaylov Eminin — müəllifi və developer-i olduğum eksperimental kibertəhlükəsizlik, süni intellekt, hardware, proqramlaşdırma və robotexnika layihəsidir.**

RF Security Monitor istiqamətinin əsas ideyası fiziki radio mühitindən əldə olunan hadisələri proqram təminatına inteqrasiya etmək və onları daha geniş kibermüdafiə ekosistemində müşahidə etməkdir.

### Laboratoriya nümayişi və inkişaf istiqamətləri

- Nəzarət olunan test pultunun RF hadisəsinin aşkarlanması;
- Uyğun sensor və mikrokontroller arasında kommunikasiya;
- RF hadisəsinin proqram interfeysində göstərilməsi;
- Hadisələrin mobil və server əsaslı monitorinqi;
- Hadisə qeydiyyatı və təhlükəsizlik jurnallarının genişləndirilməsi;
- Əlavə sensorlarla müqayisəli analiz və hadisə korrelyasiyası;
- Gələcəkdə SIEM, SOAR və anomaliya analizi ilə inteqrasiya.

**Hazırkı nümayiş RF hadisəsinin aşkarlanmasını göstərir.** Bütün radio protokollarının deşifrə edilməsi, bütün siqnalların mənbəyinin identifikasiyası və avtomatik hücum təsnifatı təsdiqlənmiş funksiyalar kimi təqdim edilmir.

Süni intellekt layihənin geniş konseptinin bir hissəsidir. Hər sadə sensor hadisəsinin aşkarlanması üçün maşın öyrənməsi tələb edilmir; deterministik qaydalar və etibarlı məlumat toplama da ağıllı təhlükəsizlik arxitekturasının vacib komponentləridir.

---

## 🧠 CASPER AI RF sisteminin konseptual arxitekturası

```text
                 CASPER AI RF SECURITY MONITOR

                    433 MHz TEST REMOTE
                            |
                     Radio Frequency
                            |
                RF Receiver / Sensor Layer
              (supported YK04 / CC1101 setup)
                            |
                    ESP32-S3 / Firmware
                            |
                     Event Processing
                            |
                 Monitoring Interface
                            |
              RF Activity / Event Notification
                            |
              Future Security Integration
                SIEM / SOAR / AI Analysis
```

Bu diaqram layihənin ümumi mühəndislik konseptini ifadə edir. Sensorların daxili konfiqurasiyası və xüsusi proqram kodları paylaşılmır.

Əsas prinsip:

**Radio Signal → Detection → Digital Event → Monitoring → Contextual Analysis → Defense**

Fiziki mühitdəki hadisəni rəqəmsal monitorinq məlumatına çevirmək təhlükəsizlik sistemlərinin inkişafında mühüm istiqamətdir.

---

## 🚨 RF Security Monitor hadisəni necə qiymətləndirə bilər?

Normal RF aktivliyinin müşahidəsi təhlükənin avtomatik təsdiqlənməsi deyil. Effektiv monitorinq sistemində müşahidə ilə təhlükəsizlik qərarını ayırmaq lazımdır.

Nümunəvi hadisə profili aşağıdakı məlumatları əhatə edə bilər:

| Sahə | İzahı |
|---|---|
| Event ID | Hadisənin unikal identifikatoru |
| Timestamp | Hadisənin qeydə alınma vaxtı |
| Sensor | Hadisəni müşahidə edən cihaz |
| Frequency / Band | Ölçülmüş və ya konfiqurasiya edilmiş tezlik diapazonu |
| Signal Metric | Avadanlıq dəstəkləyirsə, siqnal gücü və digər RF metrikaları |
| Event Type | Müşahidə edilmiş hadisənin növü |
| Status | İnformasiya, araşdırılmalı hadisə və ya təsdiqlənmiş xəbərdarlıq |
| Correlation | Digər sensor və təhlükəsizlik hadisələri ilə əlaqə |

Bu cədvəl mümkün monitorinq modelini göstərir; hər bir sahənin hazırkı prototipdə mövcud olduğu iddia edilmir.

Məsələn, test pultunun düyməsinə basılması laboratoriya üçün normal siqnal hadisəsidir. Əlavə kontekst olmadan bu hadisə hücum kimi etiketlənməməlidir.

---

## 🔐 Fixed Code və Rolling Code arasındakı fərq

Radio ilə idarə olunan sistemlər müxtəlif identifikasiya və autentifikasiya mexanizmlərinə malik ola bilər.

| Xüsusiyyət | Fixed Code | Rolling Code |
|---|---|---|
| Ümumi prinsip | Əvvəlcədən müəyyən edilmiş sabit kod | Dəyişən kodların yoxlanması |
| Təkrarlanma riski | Zəif implementasiyada daha yüksək ola bilər | Təkrarın qarşısının alınması üçün nəzərdə tutulur |
| Təhlükəsizlik | Kod və sistem dizaynından asılıdır | Kriptoqrafiya, açarların qorunması və implementasiyadan asılıdır |
| Monitorinq | Hadisə və siqnal səviyyəsində müşahidə edilə bilər | Hadisə müşahidəsi mümkündür, autentifikasiya ayrıca məsələdir |

Sabit kod əsaslı köhnə sistemlərdə etibarlı əmrin yenidən qəbul edilməsi kimi risklər meydana çıxa bilər. Rolling Code yanaşması isə uyğun mexanizmlərlə hər əməliyyatın fərqlənməsinə və əvvəlki əmrlərin təkrar istifadəsinin qarşısının alınmasına xidmət edir.

Rolling Code ifadəsi avtomatik olaraq mütləq təhlükəsizlik zəmanəti vermir. Kriptoqrafik alqoritmlər, açar idarəetməsi, sinxronizasiya və qəbuledici proqramının təhlükəsizliyi birlikdə qiymətləndirilməlidir.

Simsiz avadanlıq seçilərkən sadəcə tezlik deyil, autentifikasiya, məhsulun dəstəklənməsi və təhlükəsizlik arxitekturası da nəzərə alınmalıdır.

---

## ⚠️ RF təhlükəsizlik riskləri — radio kommunikasiya niyə qorunmalıdır?

### 1. Zəif autentifikasiya

Qəbuledici radio siqnalının həqiqiliyini etibarlı şəkildə yoxlamırsa, icazəsiz əmrlər risk yarada bilər.

### 2. Replay riskləri

Replay attack əvvəlki etibarlı kommunikasiya məlumatlarının təkrar istifadəsi ilə əlaqəli təhlükəsizlik anlayışıdır. Müdafiədə təkrarsızlıq, mesajın aktuallığının yoxlanması və güclü autentifikasiya vacibdir.

### 3. RF interference — radio maneələri

Eyni və ya yaxın tezliklərdəki müxtəlif cihazlar, elektromaqnit səs-küyü və nasaz avadanlıq radio əlaqəsinin keyfiyyətini aşağı sala bilər. Hər bir maneə kiberhücum deyil.

### 4. RF jamming — radio əlaqəsinə qəsdən maneə

Radio əlaqəsinin bilərəkdən pozulması xidmətin əlçatanlığına təhlükə yarada bilər. Belə fəaliyyət insanların təhlükəsizliyinə və digər rabitə xidmətlərinə təsir edə bilər. Laboratoriyanın məqsədi maneə yaratmaq deyil, müdafiə baxımından RF hadisələrini müşahidə etmək və rabitə dayanıqlığını anlamaqdır.

### 5. Etibarsız firmware

Mikrokontroller və qəbuledici proqramında olan təhlükəsizlik zəiflikləri radio sisteminin ümumi müdafiəsini poza bilər.

### 6. IoT və server inteqrasiyası riskləri

RF sensorlarından gələn məlumat serverə ötürülürsə, API autentifikasiyası, cihazın identifikasiyası, şəbəkənin qorunması və giriş hüquqları ayrıca qiymətləndirilməlidir.

### 7. Mərkəzləşdirilmiş müşahidənin olmaması

Fiziki təhlükəsizlik hadisələrinin qeydə alınmaması şübhəli aktivliyi fərqləndirməyi və insidentlərin səbəbini araşdırmağı çətinləşdirə bilər.

Radio tezlikli təhlükəsizlik yalnız siqnalın özü ilə məhdudlaşmır. Bütün sistemin hardware, firmware, protokol, şəbəkə və tətbiq səviyyələri nəzərə alınmalıdır.

---

## 🔴 Red Team, 🔵 Blue Team və 🟣 Purple Team — RF Security

RF təhlükəsizliyi yalnız elektronika və radiotexnika ilə əlaqəli sahə deyil. Simsiz hücum səthlərinin qiymətləndirilməsi və müdafiəsinin planlaşdırılması kibertəhlükəsizlik mühəndisliyinin də bir hissəsidir.

| İstiqamət | RF təhlükəsizliyində rolu |
|---|---|
| Red Team | İcazəli mühitdə simsiz sistemlərin etibar sərhədlərini və risklərini qiymətləndirmək |
| Blue Team | RF hadisələrini müşahidə etmək, qeydə almaq, kontekstə görə araşdırmaq və müdafiəni gücləndirmək |
| Purple Team | Tədqiqat nəticələrini monitorinq və müdafiə qaydalarının inkişafına çevirmək |
| SOC | Hadisələri digər təhlükəsizlik mənbələri ilə birlikdə qiymətləndirmək |
| Incident Response | Təsdiqlənmiş insidentlərə cavab vermək və səbəbləri araşdırmaq |

Mənim CASPER AI layihəsində əsas məqsədlərimdən biri hardware səviyyəsində yaranan hadisələri Blue Team və Purple Team yanaşmaları ilə təhlükəsizlik monitorinqinə inteqrasiya etməkdir.

Müdafiə sistemi təkcə kompüterdə yaranan log faylını deyil, uyğun sensor infrastrukturu mövcud olduqda fiziki mühitdə müşahidə olunan hadisələri də nəzərə ala bilər.

---

## 🛡️ RF Security, SOC, SIEM və SOAR inteqrasiyası

Müasir kibermüdafiə təkcə antivirus və firewall sistemləri ilə məhdudlaşmır.

SOC (Security Operations Center) müxtəlif mənbələrdən əldə olunan təhlükəsizlik məlumatlarını analiz edir. SIEM platformaları hadisələrin mərkəzləşdirilmiş toplanması və korrelyasiyasını, SOAR yanaşması isə uyğun cavab proseslərinin avtomatlaşdırılmasını dəstəkləyir.

CASPER AI Cyber Labs ekosistemində gələcək RF inteqrasiya istiqamətləri aşağıdakı yanaşmanı əhatə edə bilər:

| Texnologiya | Potensial rol |
|---|---|
| Wazuh | Strukturlaşdırılmış RF hadisələrinin mərkəzi monitorinqi və qaydalarla qiymətləndirilməsi |
| Splunk | Hadisə məlumatlarının axtarışı, zaman üzrə təhlili və vizuallaşdırılması |
| n8n | Bildiriş və təhlükəsizlik iş axınlarının avtomatlaşdırılması |
| Server API | Sensor məlumatlarının etibarlı şəkildə qəbul edilməsi |
| Android | Mobil operator interfeysi və hadisə bildirişləri |
| AI analizi | Kifayət qədər keyfiyyətli məlumat olduqda anomaliya analizi və hadisələrin prioritetləşdirilməsi |

Bu inteqrasiyalar RF prototipinin inkişaf istiqamətləridir; videoda bütün platformaların bir-biri ilə tam inteqrasiya edildiyi iddia olunmur.

Məsələn, RF hadisəsi ilə fiziki giriş sensorunun və digər təhlükəsizlik sistemlərinin hadisələri müqayisə edilə bilər. Bir mənbədən alınan məlumatın başqa mənbələrlə təsdiqlənməsi yanlış xəbərdarlıqların azaldılmasına kömək edə bilər.

---

## 🧠 Süni intellekt və radiotezlik təhlükəsizliyi

Artificial Intelligence texnologiyaları böyük həcmlərdə sensor məlumatlarının təhlilində istifadə oluna bilər. Lakin süni intellekt effektiv RF monitorinqinin yeganə və ya ilkin şərti deyil.

Maşın öyrənməsi əsaslı gələcək tədqiqatlarda aşağıdakı mövzular araşdırıla bilər:

- RF aktivliyinin normal davranış modelinin yaradılması;
- Müxtəlif hadisə tipologiyalarının təsnifatı;
- Radio mühitində qeyri-adi aktivliyin seçilməsi;
- Sensor hadisələrinin digər telemetriya ilə korrelyasiyası;
- Yanlış pozitivlərin qiymətləndirilməsi;
- Təhlükəsizlik operatoruna izahlı qərar dəstəyi.

Belə modelin effektivliyi etiketlənmiş məlumatlar, ölçmələrin keyfiyyəti, uyğun test metodologiyası və müxtəlif mühitlərdə validasiya ilə müəyyən edilməlidir.

CASPER AI konseptində süni intellektin məqsədi insanın nəzarətini əvəz etmək deyil, təhlükəsizlik hadisələrinin daha yaxşı anlaşılmasına kömək etməkdir.

---

## 🏢 RF təhlükəsizliyi hansı sahələrdə istifadə olunur?

| Sahə | Təhlükəsizlik və mühəndislik istiqaməti |
|---|---|
| Ağıllı ev | Simsiz sensorlar və idarəetmə cihazlarının qorunması |
| Fiziki təhlükəsizlik | Qapı, baryer və giriş-nəzarət sistemlərinin qiymətləndirilməsi |
| Sənaye | Simsiz telemetriyanın etibarlılığı və avadanlıq monitorinqi |
| IoT | Sensorların, cihazların və şəbəkə əlaqəsinin müdafiəsi |
| Avtomobil texnologiyaları | Modelə uyğun simsiz autentifikasiya və əlaqə sistemləri |
| Logistika | Simsiz identifikasiya və obyekt monitorinqi |
| Robotexnika | Robot və sensor platformalarının təhlükəsiz kommunikasiyası |
| Cyber Labs | Radioelektronika və icazəli təhlükəsizlik tədqiqatları |

RF təhlükəsizliyi müxtəlif sənayelərdə informasiya təhlükəsizliyi ilə fiziki təhlükəsizliyin birləşdiyi nöqtələrdən biridir.

---

## 🔒 Simsiz pult və RF sistemlərini necə qorumaq olar?

### Fərdi istifadəçilər üçün

- Pultları və təhlükəsizlik identifikasiya vasitələrini nəzarətsiz qoymayın.
- İtirilmiş və ya oğurlanmış pultları istehsalçının dəstəklədiyi qaydada sistemdən çıxartdırın.
- Zəif və köhnəlmiş idarəetmə sistemlərini müasir, autentifikasiyalı həllərlə əvəz etməyi nəzərdən keçirin.
- Gözlənilməz qapı açılması, rabitə kəsilməsi və digər nasazlıqları qeyd edin və məsul şəxslərə bildirin.
- Firmware yeniləmələri və təhlükəsizlik tövsiyələri üçün istehsalçının rəsmi məlumatlarına müraciət edin.

### Müəssisələr üçün

- Autentifikasiya və mesajların təkrardan qorunması mexanizmlərini qiymətləndirin.
- RF sistemlərinin və sensorların inventarını aparın.
- Rabitə dayanıqlığı və təhlükəsiz nasazlıq davranışını planlaşdırın.
- IoT və təhlükəsizlik sistemlərini uyğun şəbəkə segmentlərində yerləşdirin.
- Server API-lərinə girişləri məhdudlaşdırın və cihaz kimliyini yoxlayın.
- Fiziki hadisələrin vaxt sinxronizasiyasını və audit qeydlərini təşkil edin.
- Şübhəli RF aktivliyini digər təhlükəsizlik mənbələri ilə müqayisə edin.
- İcazəli mütəmadi təhlükəsizlik qiymətləndirmələri həyata keçirin.

Monitorinq sistemləri müdafiənin bir hissəsidir; təhlükəsiz autentifikasiyanın, fiziki mühafizənin və düzgün sistem arxitekturasının yerini tutmur.

---

## ⚙️ Hardware Hacking, proqramlaşdırma və robotexnika

Radioelektronika ilə kibertəhlükəsizliyi birləşdirən sistemlərdə yalnız hazır alətdən istifadə etmək kifayət deyil. Mühəndis hardware komponentlərini, firmware-i və məlumat axınını başa düşməlidir.

| Bacarıq | Praktiki tətbiq |
|---|---|
| Elektronika | RF modullarını, antenaları və sensor interfeyslərini anlamaq |
| C/C++ | Mikrokontroller və firmware proqramlaşdırması |
| Python | Məlumat emalı, API xidmətləri və təhlükəsizlik avtomatlaşdırması |
| Linux | Server infrastrukturu və xidmətlərin idarə edilməsi |
| Android / Termux | Mobil proqram təminatı və laboratoriya inteqrasiyası |
| JavaScript / HTML / CSS | Monitorinq dashboard-larının hazırlanması |
| Database / SQL | Hadisə məlumatlarının təşkili və analizi |
| Network Security | Sensor-server əlaqəsinin təhlükəsizliyinin təmin edilməsi |

**Hazır texnologiyalarla kifayətlənmə — öz təhlükəsizlik sistemini yarat!**

CASPER AI və Cyberdeck layihələrinin mühəndislik fəlsəfəsi bundan ibarətdir: elektronika, mikrokontroller, şəbəkə, proqramlaşdırma və təhlükəsizlik texnologiyalarını vahid praktiki layihədə birləşdirmək.

Öz sistemini hazırlayan developer yalnız funksiyanın necə işlədiyini deyil, onun hansı şəraitdə işləmədiyini və hansı təhlükəsizlik risklərinə malik olduğunu da öyrənir.

---

## 🇦🇿 Azərbaycanda kibertəhlükəsizlik, hacker dərsləri və RF Security

CyberShieldy Academy konseptində kibertəhlükəsizlik tədrisi nəzəri bilikləri praktiki laboratoriya metodologiyası ilə birləşdirməyə əsaslanır.

Azərbaycanda kibertəhlükəsizlik kursları, ethical hacking, hacker dərsləri, penetration testing, Red Team, Blue Team, proqramlaşdırma və robotexnika öyrənmək istəyən şəxslər üçün radio tezlikli cihazların təhlükəsizliyi əhəmiyyətli inkişaf istiqamətlərindən biridir.

| Tədris və tədqiqat istiqaməti | Əsas bacarıq |
|---|---|
| Ethical Hacking & Pentest | İcazəli təhlükəsizlik qiymətləndirilməsi |
| Red Team | Hücum səthinin və etibar sərhədlərinin təhlili |
| Blue Team | Təhlükəsizlik hadisələrinin aşkarlanması və araşdırılması |
| Purple Team | Tədqiqatların müdafiə qaydalarına çevrilməsi |
| SOC / SIEM / SOAR | Monitorinq, log analizi və avtomatlaşdırma |
| Wireless Security | Simsiz kommunikasiya və şəbəkə təhlükəsizliyi |
| RF Security | Radioelektronika və radiotezlik monitorinqi |
| Hardware & Embedded Security | Mikrokontroller və fiziki cihaz təhlükəsizliyi |
| IoT Security | Ağıllı cihazların və sensorların qorunması |
| Coding / Python | Praktiki proqramlaşdırma və təhlükəsizlik avtomatlaşdırması |
| Web Development | Veb interfeysləri, API və backend sistemləri |
| Robotexnika | Sensorlar, elektronika və idarəetmə sistemləri |
| Artificial Intelligence | Məlumat təhlili və ağıllı təhlükəsizlik konseptləri |

Məqsəd tələbələri yalnız hazır təhlükəsizlik proqramlarının istifadəçisinə çevirmək deyil. Məqsəd onların problemləri müstəqil analiz etmək, proqram təminatı yazmaq, fiziki cihazları inteqrasiya etmək və təhlükəsizlik mexanizmləri inkişaf etdirmək bacarıqlarını formalaşdırmaqdır.

---

## ❓ Tez-tez verilən suallar — RF Security FAQ

### RF nədir və açılışı necədir?

RF — Radio Frequency — radio tezliyi deməkdir. Radio dalğaları simsiz kommunikasiya və müxtəlif elektron sistemlərin idarə olunması üçün istifadə edilir.

### 433 MHz nədir?

433 MHz radio tezliyidir. Bu diapazonda işləyən bəzi cihazlara uzaqdan idarəetmə pultları, simsiz sensorlar və telemetriya sistemləri daxildir.

### 433 MHz pultun siqnalını aşkar etmək mümkündürmü?

Bəli. Uyğun tezlik diapazonunda işləyən sensor və ya qəbuledici, uyğun antena və proqram təminatı ilə müəyyən RF hadisələrinin müşahidəsi mümkündür.

### Pultun RF siqnalının aşkarlanması onun kopyalanması deməkdir?

Xeyr. Aşkarlama radio aktivliyinin müşahidəsidir. Məlumatın qəbul edilməsi, anlaşılması, autentifikasiyası və başqa əməliyyatlar ayrı anlayışlardır.

### CC1101 nədir?

CC1101 müəyyən Sub-GHz diapazonlarında işləyən, mikrokontrollerlə idarə olunan radio qəbul-ötürmə çipidir.

### ESP32-S3 özü 433 MHz siqnal qəbul edə bilərmi?

Standart daxili Wi-Fi və BLE radio hissəsi 2.4 GHz-də işləyir. 433 MHz siqnalları üçün uyğun xarici RF qəbuledicisi tələb olunur.

### SDR nədir?

SDR — Software Defined Radio — radio sistemlərinin müəyyən funksiyalarının proqram təminatı vasitəsilə həyata keçirildiyi texnologiya istiqamətidir.

### RF ilə RFID eynidirmi?

Xeyr. RF radio tezliyi üçün geniş anlayışdır. RFID radio tezliyindən istifadə edən xüsusi identifikasiya texnologiyaları ailəsidir.

### RF siqnalları Wi-Fi və Bluetooth-dan fərqlənirmi?

Wi-Fi və Bluetooth da RF texnologiyalarından istifadə edir, lakin onların kommunikasiya standartları çoxsaylı Sub-GHz pult protokollarından fərqlidir.

### RF monitor bütün tezlikləri aşkarlaya bilərmi?

Xeyr. Sensorun və ya qəbuledicinin tezlik diapazonu, antenası, həssaslığı, bant genişliyi və proqram konfiqurasiyası onun imkanlarını məhdudlaşdırır.

### RSSI ilə pultun məsafəsini dəqiq ölçmək olar?

Tək RSSI göstəricisi ilə dəqiq məsafə müəyyən etmək etibarlı deyil. Ətraf mühit, antena və ötürücü gücü kimi amillər də nəticəyə təsir edir.

### RF interference və jamming arasında fərq nədir?

Interference radio kommunikasiyasına təsir edən maneədir və təsadüfi şəkildə də yarana bilər. Jamming isə rabitəni qəsdən pozmaqla əlaqəli anlayışdır.

### CASPER AI 433 MHz RF laboratoriyasında nə göstərir?

Test pultu aktivləşdirildikdə RF hadisəsinin aşkarlanması və təhlükəsizlik monitorinqi interfeysində müşahidə edilməsi konsepti nümayiş etdirilir.

### CASPER AI bütün RF hücumlarını aşkarlayırmı?

Xeyr. Hazırkı prototipin nümayişi nəzarət olunan RF hadisələrinin müşahidəsinə əsaslanır. Daha geniş hadisə təsnifatı əlavə sensorlar, testlər və validasiya tələb edir.

### RF Security Blue Team ilə necə əlaqəlidir?

RF və fiziki sensor hadisələrinin qeydə alınması, normal aktivlikdən fərqləndirilməsi və digər təhlükəsizlik mənbələri ilə müqayisəsi müdafiə yönümlü monitorinqin bir hissəsi ola bilər.

### RF Security öyrənmək üçün hansı biliklər lazımdır?

Elektromaqnit dalğaları haqqında əsas anlayışlar, elektronika, mikrokontrollerlər, proqramlaşdırma, şəbəkə təhlükəsizliyi və etik laboratoriya metodologiyası faydalı başlanğıc istiqamətləridir.

### CASPER AI layihəsinin müəllifi kimdir?

CASPER AI layihəsinin müəllifi və developer-i Savaylov Emindir. Layihə kibertəhlükəsizlik, hardware, süni intellekt, proqramlaşdırma və robotexnika konseptlərini birləşdirir.

---

## 👨‍💻 Müəllif haqqında — Savaylov Emin

### 🤖 CASPER AI Creator & Developer

**Savaylov Emin — CASPER AI layihəsinin müəllifi və developer-i, kibertəhlükəsizlik mütəxəssisi, Red Team, Blue Team və Purple Team istiqamətləri üzrə təlimçi.**

- 🤖 CASPER AI Creator & Developer
- 🛡️ Cybersecurity Specialist
- 🔴 Red Team & Ethical Hacking
- 🔵 Blue Team & Cyber Defense
- 🟣 Purple Team & Security Integration
- 📊 SOC, SIEM & SOAR
- 📡 RF & Wireless Security Research
- 🔬 Hardware & Embedded Security
- 📱 Mobile & Telecom Security
- 💻 Software Development & Coding
- 🌐 Web Development
- 🧠 Artificial Intelligence & Cybersecurity
- ⚙️ Robotics & IoT
- 🖥️ Linux & Windows Security
- 🎓 Kibertəhlükəsizlik və proqramlaşdırma üzrə təlimçi
- 🏫 CyberShieldy Academy
- 🧪 AI Cyber Labs
- 🇦🇿 Azerbaijan — Baku

🌐 **[CyberShieldy.com](https://cybershieldy.com)**

Məqsədim Azərbaycanda kibertəhlükəsizlik, proqramlaşdırma, elektronika, süni intellekt və robotexnika istiqamətlərinin vahid praktiki tədris və tədqiqat ekosistemində inkişafına töhfə verməkdir.

---

## 🔗 Oxşar məqalələr — CyberShieldy

- [CASPER AI — RFID Card Cloning, Chameleon Ultra və RFID Security](https://cybershieldy.com/posts/casper-ai-rfid-card-cloning-chameleon-ultra-security)
- [CASPER AI — Wireless Security Lab](https://cybershieldy.com/posts/casper-ai-wireless-hacking-tools-pentest)
- [CASPER AI — Pentest və Cybersecurity Robot](https://cybershieldy.com/posts/casper-ai-pentest-cybersecurity-robot)
- [SIM Card Hacking, LTE/5G Security və CASPER AI](https://cybershieldy.com/posts/casper-ai-sim-card-hacking-mobile-security-5g)
- [EMG əzələ sensoru, ESP32 və CASPER AI](https://cybershieldy.com/posts/emg-ezele-sensoru-telefon-casper-ai-kibertehlukesizlik-robotexnika)
- [CASPER AI — Rogue AP Detection](https://cybershieldy.com/posts/casper-ai-wifi-security-rogue-ap-detection)
- [Red Team və Blue Team fərqləri](https://cybershieldy.com/posts/red-team-vs-blue-team)
- [SIEM nədir?](https://cybershieldy.com/posts/siem-nedir)

---

## 📚 Texniki resurslar

- [Texas Instruments — CC1101 məhsul məlumatı](https://www.ti.com/product/CC1101)
- [CC1101 — rəsmi texniki sənəd](https://www.ti.com/lit/ds/symlink/cc1101.pdf)
- [Espressif — ESP32-S3 platformasının texniki icmalı](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/product-overview.html)
- [International Telecommunication Union (ITU)](https://www.itu.int/)
- [NIST Computer Security Resource Center](https://csrc.nist.gov/)
- [CISA — Cybersecurity and Infrastructure Security Agency](https://www.cisa.gov/)
- [OWASP Foundation](https://owasp.org/)

---

## ⚖️ Ethical Hacking, hüquqi məsuliyyət və intellektual mülkiyyət

Bu məqalə kibertəhlükəsizlik maarifləndirilməsi, radiotexnika təhsili, elektronika, proqramlaşdırma və müdafiə yönümlü təhlükəsizlik tədqiqatları üçün hazırlanıb.

CASPER AI nümayişində məqsəd öz laboratoriya avadanlığım və test pultum vasitəsilə RF hadisəsini müşahidə etməkdir.

Başqa şəxslərin simsiz idarəetmə sistemlərinə icazəsiz müdaxilə, qorunan kommunikasiyaların icazəsiz ələ keçirilməsi, giriş-nəzarət mexanizmlərinin pozulması və rabitəyə zərərli maneə yaradılması layihənin məqsədi deyil.

Radio avadanlığından istifadə zamanı müvafiq yerli tezlik bölgüsü, güc məhdudiyyətləri və digər hüquqi tələblər nəzərə alınmalıdır.

CASPER AI layihəsinin xüsusi proqram təminatı, daxili alqoritmləri, autentifikasiya məlumatları və server konfiqurasiyaları məqalədə açıqlanmır.

---

## 🚀 Nəticə — From Radio Frequency to Intelligent Cyber Defense

Kiçik bir pultun düyməsinə basılması gözlə görünməyən radio hadisəsi yaradır. Uyğun elektronika və proqram təminatı vasitəsilə bu hadisəni müşahidə edilə bilən rəqəmsal məlumat formasına çevirmək mümkündür.

CASPER AI RF Security Monitor layihəsinin əsas ideyası radio tezlikləri, embedded hardware, proqramlaşdırma və kibertəhlükəsizlik monitorinqini bir mühəndislik konseptində birləşdirməkdir.

Radio dalğalarını anlamaq, simsiz kommunikasiya texnologiyalarını öyrənmək və müdafiə sistemləri yaratmaq gələcəyin təhlükəsizlik mütəxəssisləri üçün vacib praktiki bacarıqlardır.

**Görünməyən siqnalları görünən təhlükəsizlik məlumatına çevir.**

**Radio Frequency + Hardware + Software + Network + Robotics + Artificial Intelligence + Cybersecurity**

**CASPER AI — Beyond Traditional Cybersecurity.**

**Research. Develop. Analyze. Detect. Defend.**

🤖 **Created & Developed by Savaylov Emin**

📡 RF Security | 🔴 Red Team | 🔵 Blue Team | 🟣 Purple Team

💻 Coding | 🌐 Web Development | ⚙️ Robotics

🧠 Artificial Intelligence | 🛡️ Cybersecurity

🇦🇿 **CyberShieldy — Azerbaijan**

🎬 **[CASPER AI RF Signal Detection laboratoriya videosunu izlə](https://www.instagram.com/reel/DgxbSrFtBJ_/)**

🌐 **[CyberShieldy — Azərbaycanda kibertəhlükəsizlik, hacker dərsləri, proqramlaşdırma, süni intellekt və robotexnika](https://cybershieldy.com)**

---

{% include cyber-popup.html %}
