# NetExec — Ağ Güvenliği Testinde Uzmanlaşma Rehberi

[**Kitabı PDF olarak aç**](NetExec-Ag-Guvenligi.pdf)

**Cuma KURT** · **Versiyon 1.1** · Aralık 2026  
**Türkçe** · 344 sayfa · 24 bölüm ve 17 ek · NetExec v1.5.1

Bu rehber, yetkili ağ güvenliği değerlendirmelerini kurulum ve keşiften kanıt toplamaya, tespit geliştirmeye ve raporlamaya kadar ele alır. Protokol örneklerini, sonuçların nasıl yorumlandığını ve aynı etkinliğin sistem günlüklerinde ve ağ telemetrisinde hangi izleri bıraktığını birlikte açıklar.

## Okuma rehberi

- **NetExec’e yeni başlayanlar** 1–5. bölümlerden başlayabilir, Ek A’yı başvuru kaynağı olarak kullanabilir.
- **Sistem yöneticileri ve güvenlik testi uzmanları** 6–20. bölümlerde protokol ve erişim denetimlerini, 24. bölümde kapsam ve raporlama ilkelerini bulabilir.
- **Savunma ve olay müdahale ekipleri** 23. bölümü, Ek L’deki sorguları, Ek O’daki telemetri matrisini ve Ek P’deki vaka incelemelerini birlikte okuyabilir.
- **Geliştiriciler ve eğitimciler** 21–22. bölümlerde modül geliştirme ve yapılandırmayı, Ek F, G ve M’de laboratuvarı, örnek senaryoyu ve değerlendirme ölçütlerini bulabilir.

## Ön bölümler

- **Künye.** Baskı, hedeflenen NetExec sürümü, kitap lisansı ve yetkili kullanım çerçevesi.
- **Önsöz.** Rehberin hedef kitlesi, NetExec’in ağ değerlendirmelerindeki yeri ve örneklerin savunma açısından nasıl ele alındığı.
- **Bu Kitabı Nasıl Kullanmalısınız?** Okuma sırası, komut örneklerindeki yer tutucular, uygulama ve savunma kutuları, laboratuvar yaklaşımı ve kendini değerlendirme.

## I. Temeller ve Kurulum

1. **NetExec Nedir, Neden Var?** Aracın geçmişi, desteklediği protokoller, komutların arka planda nasıl işlendiği ve çıktıdaki erişim göstergelerinin anlamı.
2. **Kurulum ve İlk Yapılandırma.** Linux, Windows, macOS, Docker ve kaynak koddan kurulum seçenekleri, kabuk tamamlama, çalışma dizinleri, sürüm izolasyonu ve kurulum doğrulaması.
3. **Komut Satırının Anatomisi.** Global ve protokole özgü seçenekler, hedef biçimleri, kimlik bilgisi girdileri, kabuk kaçış kuralları, DNS ve çıktı yönetimi.
4. **Hedefler, Kimlik Doğrulama ve Kerberos.** NTLM, Kerberos, sertifika ve LAPS, yerel ve etki alanı hesapları, güven ilişkileri, konuk erişimi ve kimlik doğrulama hataları.
5. **Çıktı, Loglama ve Veritabanı.** Çalışma alanları, günlükler, veritabanı kabuğu, SQLite, yedekleme, hassas değerleri maskeleme ve raporlanabilir çıktı.

## II. SMB ile Windows Ağları

6. **SMB Keşfi ve Yüzey Analizi.** Sunucu ve işletim sistemi envanteri, SMB sürümleri, imzalama, konuk erişimi, ağ arayüzleri ve relay riski.
7. **Parola Püskürtme ve Kimlik Doğrulama Stratejisi.** Parola politikaları, hesap kilitlenmesi, protokoller arasındaki farklar ve kimlik doğrulama sonuçlarının yorumlanması.
8. **Paylaşımlar, Dosyalar ve Spidering.** Paylaşım ve dizin envanteri, dosya aktarımı ve arama, paylaşım izinleri, yedek paylaşımı örneği ve hassas veri yönetimi.
9. **Kullanıcılar, Gruplar ve Oturumlar.** Yerel ve etki alanı hesapları, grup üyelikleri, etkin oturumlar, bilgisayar hesapları ve bu gözlemler arasındaki ilişkiler.
10. **Uzaktan Komut Çalıştırma.** Windows’ta yürütme yöntemlerinin bıraktığı izler, CMD ve PowerShell çıktıları, kodlama, izin sınırları ve kanıt kaydı.
11. **Kimlik Bilgisi Hasadı.** SAM, LSA, NTDS, LSASS, DPAPI ve uygulamaların kimlik bilgisi saklama biçimleri, maruziyet ve toplanan verinin korunması.
12. **SMB Zafiyet Modülleri ve Doğrulama.** ZeroLogon, noPAC, PrintNightmare, SMBGhost ve MS17-010 gibi açıkların kontrol kapsamı, ön bulguların yorumlanması ve raporlanması.
13. **SMB Uygulama ve Yapılandırma Modülleri.** Spooler, WebDAV, IIS, BitLocker, EDR, NTLM ilkeleri, grup ilkeleri ve kayıt defteri üzerinden yapılandırma denetimleri.
14. **Yetki Yükseltme, Taklit ve Delegasyon.** Grup ve hesap yetkileri, Windows erişim belirteçleri, delegasyon, yerel yönetici hesapları ve yanlış yapılandırmaların etkileri.

## III. Active Directory ve Windows Protokolleri

15. **LDAP ile Active Directory Keşfi.** Kullanıcılar, gruplar, OU’lar ve bilgisayarlar, dizin sorguları, parola politikaları, gMSA, erişim listeleri, güven ilişkileri ve kanal bağlama.
16. **Kerberos Saldırı Yüzeyi ve AD CS.** Kerberos biletleri, hizmet hesapları, delegasyon, sertifika şablonları, AD CS yapılandırma riskleri ve savunma sinyalleri.
17. **WinRM ve WMI.** Uzak yönetim kanalları, bağlantı ve taşıma seçenekleri, çıktı ve dosya aktarımı, ağ envanteri ve SMB ile karşılaştırma.
18. **RDP ve VNC.** Etkileşimli uzak masaüstü, NLA ve sertifikalar, bağlantı davranışı, ekran görüntüsü kanıtı ve erişim denetimleri.
19. **MSSQL.** SQL ve Windows kimlik doğrulaması, veritabanı envanteri, sunucu yetkileri, bağlı sunucular, yedekler, şifreleme ve hassas veri riskleri.

## IV. Unix ve Veri Protokolleri

20. **SSH, FTP, NFS ve PostgreSQL.** SSH’de parola ve anahtar tabanlı kimlik doğrulama, FTP’de anonim erişim, NFS paylaşım izinleri ve PostgreSQL desteğinin sürüme göre durumu.

## V. Uzmanlık, Savunma ve Meslek

21. **Modül Geliştirme ve Otomasyon.** Modül API’si ve yaşam döngüsü, seçenek tanımlama, hata yönetimi, test, paketleme, sürüm uyumu ve yayın öncesi inceleme.
22. **İleri Yapılandırma ve Ölçekli Kullanım.** Çalışma alanları, müşteri profilleri, kapsam denetimi, günlüğe kaydetme, eşzamanlılık, zaman aşımı, DNS ve VPN ortamları, CI ve entegrasyonlar.
23. **Savunma, Tespit ve Sertleştirme.** Windows olayları ve ağ telemetrisi, SMB ve kimlik doğrulama sinyalleri, Sigma, KQL ve SPL sorguları, sertleştirme ve tespit doğrulaması.
24. **Metodoloji, Raporlama, Etik ve Hukuk.** Yazılı yetki, test kapsamı, kanıt toplama, etki ve düzeltme önerileriyle bulgu yazımı, rapor kalitesi ve test sonrası temizlik.

## Ekler

- **Ek A · Hızlı Başvuru.** Genel ve protokole özgü seçenekler, kimlik doğrulama biçimleri ve modül kullanımına ilişkin başvuru tabloları.
- **Ek B · Modül Dizini.** İşlevlerine göre gruplanan modüller, taşınan veya kaldırılan adlar ve v1.5.1 uyumluluğu.
- **Ek C · Sorun Giderme.** Kurulum, bağlantı, kimlik doğrulama, protokol, veritabanı ve sürüm sorunları için belirti ve teşhis önerileri.
- **Ek D · Sözlük.** Windows, Active Directory, protokoller, kriptografi ve NetExec terimlerinin alfabetik açıklamaları.
- **Ek E · Kaynakça.** NetExec belgeleri, üretici belgeleri, protokol standartları, RFC’ler ve güvenlik araştırmaları.
- **Ek F · Laboratuvar Kurulumu.** İzole Windows ve Linux topolojisi, Active Directory, Sysmon, olay iletimi, anlık görüntüler, geri dönüş ve ayrıntılı doğrulama kontrol listesi.
- **Ek G · Uçtan Uca Senaryo.** Kurgusal bir değerlendirmenin görev tanımı, erişim ve paylaşım gözlemleri, kanıtların birleştirilmesi, temizlik ve örnek rapor yapısı.
- **Ek H · Dizin.** Terimlerden, protokollerden ve araç adlarından ilgili kitap bölümlerine erişim.
- **Ek I · Kapsam Matrisi.** Protokol ve özelliklerin kitap bölümleriyle eşleştirilmesi ve kapsam sınırları.
- **Ek J · Relay, Pivot ve Araç Zinciri.** SMB relay, ağ segmentleri arasında erişim, DNS ve Kerberos bağımlılıkları, araçların rolleri ve tespit noktaları.
- **Ek K · Çevrimdışı Kırma.** Hash türleri, hashcat ve John the Ripper’ın rolleri, parola denetimleri ve hassas kanıtın işlenmesi.
- **Ek L · Tespit Sorguları Kütüphanesi.** Kimlik doğrulama, süreç yürütme ve AD CS olayları için sorgu örnekleri, Sysmon yapılandırması ve eşik doğrulaması.
- **Ek M · Alıştırma Çözümleri.** 48 alıştırmanın yanıtları, beklenen gözlemler, puanlama ölçütleri ve laboratuvar kontrol listesi.
- **Ek N · Sürüm Uyumluluk Notları.** v1.5.1 ile ana dal arasındaki farklar, değişen seçeneklerin karşılıkları, kurulu sürümü doğrulama ve bilinen sorunlar.
- **Ek O · Tespit Kapsam Matrisi.** Etkinlik, olay kaynağı ve telemetri eşleştirmeleri, veri boşlukları ve tespit kapsamının ölçülmesi.
- **Ek P · Olay İncelemeleri ve Müdahale Kararları.** SMB relay, Kerberos biletleri, AD CS’de ESC8 ve ESC1 ayrımı, NFS ve SMB arşiv paylaşımlarında izin taşması üzerine dört vaka.
- **Ek Q · İlk Tarama ve Karar Rehberi.** İlk tarama özeti, protokol ve kimlik doğrulama seçimi, hata kodlarının yorumlanması ve tespit açısından değerlendirme.

## Kitabın lisansı

Kitabın metni, şemaları, tabloları ve özgün örnekleri **GNU Affero Genel Kamu Lisansı’nın yalnızca 3. sürümü** (`AGPL-3.0-only`) kapsamında yayımlanır.

Lisans, kitabı çoğaltmanıza, paylaşmanıza ve uyarlamanıza izin verir. Bir uyarlamayı dağıtırken mevcut telif ve lisans bildirimlerini koruyun, yaptığınız değişiklikleri belirtin ve uyarlamayı aynı lisans koşullarıyla sunun. [Lisansın tam metni](LICENSE)
