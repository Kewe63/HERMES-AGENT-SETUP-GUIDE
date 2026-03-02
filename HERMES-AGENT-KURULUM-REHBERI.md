# Hermes Agent - Tam Kapsamlı Kurulum Rehberi (macOS & Windows)

> **70M $ yatırım almış [@NousResearch](https://github.com/NousResearch) Hermes Agent'i sıfırdan kurup çalıştırma rehberi**

Bu rehberde Hermes Agent'i macOS ve Windows (WSL/Ubuntu) üzerinde adım adım kurmayı öğrenecek, sorun giderme, SSS ve gelişmiş ipuçlarıyla tam donanımlı bir kurulum yapacaksınız.

---

## 📋 İçindekiler

1. [Hermes Agent Nedir?](#-hermes-agent-nedir)
2. [Sistem Gereksinimleri](#-sistem-gereksinimleri)
3. [Sunucu Gerekli mi?](#-sunucu-gerekli-mi)
4. [WSL Kurulumu (Windows)](#-wsl-kurulumu-windows)
5. [Gerekli Temel Araçları Kurun](#-gerekli-temel-araçları-kurun)
6. [Hermes Agent Kurulumu](#-hermes-agent-kurulumu)
7. [Login ve Abonelik](#-login-ve-abonelik)
8. [Model Seçimi](#-model-seçimi)
9. [Hermes'i Başlatın](#-hermesi-başlatın)
10. [Kurulumu Doğrulayın](#-kurulumu-doğrulayın)
11. [Yapılandırma Seçenekleri](#-yapılandırma-seçenekleri)
12. [Hermes'i Güncelleyin](#-hermesi-güncelleyin)
13. [Güvenlik ve İzinler](#-güvenlik-ve-izinler)
14. [Sorun Giderme](#-sorun-giderme)
15. [Fiyatlandırma Detayları](#-fiyatlandırma-detayları)
16. [Performans İpuçları](#-performans-ipuçları)
17. [Alternatif Kurulum Yöntemleri](#-alternatif-kurulum-yöntemleri)
18. [Sık Sorulan Sorular (SSS)](#-sık-sorulan-sorular-sss)
19. [Destek ve Topluluk](#-destek-ve-topluluk)

---

## 🤖 Hermes Agent Nedir?

Hermes Agent, **terminal üzerinde çalışan** ve **araç kullanabilen** bir yapay zeka agent'ıdır. Klasik bir chatbot gibi sadece metin üretmez:

- ✅ Komut çalıştırabilir
- ✅ Dosya okuyup yazabilir
- ✅ Görevleri adımlara bölüp ilerleyebilir
- ✅ Yaptığı işleri kalıcı hale getirebilir

**Kısacası:** Hermes'i, sadece konuştuğun bir AI'dan ziyade bilgisayarında **iş yapan bir yardımcı agent** gibi düşünebilirsin.

### Örnek Kullanım Alanları

| Kullanım Alanı | Açıklama |
|---------------|----------|
| 📁 Klasör Analizi | Bilgisayardaki klasörleri inceletip ne işe yaradıklarını anlatma |
| 📝 Dosya İşlemleri | Dosya oluşturma, düzenleme ve içerik yazdırma |
| 📋 Planlama | Yapılacaklar listesi, haftalık plan veya çalışma planı hazırlatma |
| 🔍 Araştırma | Bir konu hakkında araştırma yaptırıp kısa özet çıkartma |
| 💻 Kod İnceleme | Kod dosyalarını inceletip açıklama veya düzenleme yaptırma |
| 🤖 Otomasyon | Tekrar eden işleri adımlara bölüp otomasyon akışı hazırlatma |

---

## 💻 Sistem Gereksinimleri

### Minimum Gereksinimler

| Bileşen | Gereksinim |
|---------|------------|
| **RAM** | 4 GB (8 GB önerilen) |
| **İşlemci** | Çift çekirdek (2015 veya sonrası) |
| **Disk Alanı** | 500 MB boş alan |
| **İnternet** | API bağlantısı için gerekli |

### Desteklenen İşletim Sistemleri

| İşletim Sistemi | Versiyon |
|-----------------|----------|
| Windows | 10/11 (WSL2 ile) |
| macOS | 11.0 (Big Sur) veya üzeri |
| Linux | Ubuntu 20.04+, Debian 10+, Fedora 33+ |

### Gerekli Yazılımlar

| Yazılım | Versiyon | Notlar |
|---------|----------|--------|
| Python | 3.8+ | Genellikle dahil |
| Git | Herhangi bir güncel versiyon | Kurulum için |
| curl | Herhangi bir güncel versiyon | Kurulum için |
| WSL2 | En güncel | Sadece Windows |

---

## 1️⃣ Sunucu Gerekli mi?

**Hayır, şart değil.**

Kurulumu doğrudan şu ortamlarda yapabilirsiniz:

| Platform | Ortam |
|----------|-------|
| macOS | Terminal |
| Windows | WSL (Ubuntu) |
| Linux | Native terminal |

Ekstra sunucu kiralayıp masraf yapmanıza gerek yok.

---

## 2️⃣ WSL Kurulumu (Windows)

Windows kullanıcılarının önce WSL kurması gerekiyor:

### Adım Adım Kurulum:

1. PowerShell'i Yönetici olarak açın
2. Şu komutu çalıştırın:
   ```powershell
   wsl --install
   ```
3. Bilgisayarınızı yeniden başlatın
4. Ubuntu otomatik olarak başlayacak
5. Kullanıcı adı ve şifre oluşturun

### Alternatif: Manuel WSL Kurulumu

🔗 [Microsoft WSL Kurulum Rehberi](https://learn.microsoft.com/tr-tr/windows/wsl/install)

### WSL Kurulumunu Doğrulayın:

```bash
wsl --list --verbose
```

---

## 3️⃣ Gerekli Temel Araçları Kurun

### Ubuntu/WSL:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl
```

### macOS:

```bash
xcode-select --install
```

### Kurulumları Doğrulayın:

```bash
git --version
curl --version
```

---

## 4️⃣ Hermes Agent Kurulumu

### macOS + WSL (Aynı Komut):

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

Kurulum bittikten sonra menü açılacak. Yön tuşlarıyla **"Exit"** seçip çıkın.

### Kurulumu Doğrulayın:

```bash
which hermes
hermes --version
```

---

## 5️⃣ Login ve Abonelik

### Shell Yapılandırmasını Yükleyin:

**Linux/WSL:**
```bash
source ~/.bashrc
hermes login
```

**macOS:**
```bash
source ~/.zshrc
hermes login
```

### Abonelik Adımları:

1. Terminalde gösterilen **"Open"** linkini kopyalayın
2. Tarayıcınızda açın
3. **Billing** sekmesine tıklayın
4. **10 dolarlık abonelik** planını seçin
5. Promosyon kodu olarak **`HERMESAGENT`** yazın
6. **Apply** butonuna tıklayın
7. Ödemeyi tamamlayın (promo kodu ile 0$ olacak)
8. Terminal linkine dönüp **Approve** butonuna tıklayın

> ⚠️ **Promo kodları sınırlı sayıdadır - hızlı olun!**

### Login Durumunu Kontrol Edin:

```bash
hermes auth status
```

---

## 6️⃣ Model Seçimi

Login işlemini tamamladıktan sonra terminale dönün. Yön tuşlarıyla istediğiniz modeli seçip Enter'a basın.

### Mevcut Modeller (değişebilir):

| Model | En İyi Kullanım | Hız |
|-------|-----------------|-----|
| Hermes 3 Llama | Genel görevler | Hızlı |
| Hermes 3 Mistral | Karmaşık akıl yürütme | Orta |
| Claude Haiku | Hızlı yanıtlar | Çok Hızlı |

---

## 7️⃣ Hermes'i Başlatın

### macOS + WSL (Aynı Komut):

```bash
hermes
```

Başarılıysa chat ekranı açılır.

---

## 8️⃣ Kurulumu Doğrulayın - Test Edin!

Hermes'i şu basit komutla test edin:

```
Bugün yapacaklarım için Türkçe kısa bir yapılacaklar listesi oluştur ve bunu masaüstüne `todo.txt` olarak kaydet.
```

Bu şunları doğrular:

- ✅ Hermes doğru kurulmuş ve çalışıyor
- ✅ Komutları anlıyor ve metin üretebiliyor
- ✅ Dosya oluşturabiliyor

### Oluşturulan Dosyayı Doğrulayın:

Yeni bir terminal oturumu açıp şu komutu çalıştırın:

```bash
ls -l ~/Desktop/todo.txt
cat ~/Desktop/todo.txt
```

---

## 9️⃣ Yapılandırma Seçenekleri

### Mevcut Yapılandırmayı Görüntüleyin:

```bash
hermes config --show
```

### Yaygın Yapılandırma Seçenekleri:

| Ayar | Komut | Açıklama |
|------|-------|----------|
| Varsayılan Model | `hermes config set model <isim>` | Varsayılan modeli değiştir |
| Çalışma Dizini | `hermes config set workdir <yol>` | Varsayılan çalışma klasörünü ayarla |
| API Zaman Aşımı | `hermes config set timeout <saniye>` | İstek zaman aşımını ayarla |
| Ayrıntılı Mod | `hermes config set verbose true` | Detaylı loglamayı aktif et |

### Yapılandırma Dosyası Konumu:

- **Linux/WSL:** `~/.config/hermes/config.yaml`
- **macOS:** `~/.config/hermes/config.yaml`

### Proxy Ayarları (gerekirse):

```bash
export http_proxy="http://proxy.example.com:8080"
export https_proxy="http://proxy.example.com:8080"
hermes
```

---

## 🔟 Hermes'i Güncelleyin

### Güncellemeleri Kontrol Edin:

```bash
hermes update --check
```

### En Güncel Versiyona Güncelleyin:

```bash
hermes update
```

### Yeniden Kurulum (gerekirse):

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash -s -- --force
```

### Mevcut Versiyonu Kontrol Edin:

```bash
hermes --version
```

---

## 🔒 Güvenlik ve İzinler

### Dosya İzinleri:

Hermes'in gerekli izinlere sahip olduğundan emin olun:

```bash
chmod 755 ~/.hermes
chmod 600 ~/.hermes/config.yaml
```

### Güvenlik Duvarı/Antivirüs:

Şunlar için istisna ekleyin:

- `hermes` çalıştırılabilir dosyası
- Python yorumlayıcısı
- `api.nousresearch.com` adresine giden bağlantılar

### API Anahtarı Güvenliği:

- API anahtarlarınızı asla paylaşmayın
- Anahtarlar `~/.hermes/credentials` içinde saklanır
- Dosya izinleri `600` olmalıdır (sadece sahip okuma/yazma)

```bash
ls -la ~/.hermes/credentials
```

### Önerilen Güvenlik Uygulamaları:

| Uygulama | Komut/Eylem |
|----------|-------------|
| Dosya izinlerini kontrol et | `ls -la ~/.hermes/` |
| Kimlik bilgilerini güvenceye al | `chmod 600 ~/.hermes/credentials` |
| Logları incele | `cat ~/.hermes/logs/agent.log` |
| Düzenli güncelle | `hermes update` |

---

## 🐛 Sorun Giderme

### Yaygın Hatalar ve Çözümleri

#### ❌ "hermes: command not found" hatası

**Neden:** PATH güncellenmemiş veya kurulum tamamlanmamış

**Çözüm:**
```bash
source ~/.bashrc    # Linux/WSL
source ~/.zshrc     # macOS
# VEYA
export PATH="$HOME/.hermes/bin:$PATH"
```

#### ❌ Promosyon kodu çalışmıyor

**Olası nedenler:**
- Kodun süresi dolmuş
- Kod zaten kullanılmış
- Kod limiti dolmuş

**Çözüm:**
- Discord'dan alternatif kodlar deneyin
- Discord'dan destek alın
- Twitter'da yeni kodları kontrol edin

#### ❌ Login linki açılmıyor

**Çözüm:**
1. URL'yi manuel olarak kopyalayın
2. Gizli/Özel tarayıcı modunu deneyin
3. Tarayıcı önbelleğini temizleyin
4. Farklı bir tarayıcı deneyin

#### ❌ Model yüklenmiyor

**Çözüm:**
```bash
hermes config clear-cache
hermes restart
```

#### ❌ WSL dosya sistemi erişim sorunları

**Çözüm:**
```bash
# WSL terminalinde
sudo mount -t drvfs C: /mnt/c
# Veya WSL'yi yeniden başlatın
wsl --shutdown
```

#### ❌ "İzin reddedildi" hataları

**Çözüm:**
```bash
chmod -R 755 ~/.hermes
chmod 600 ~/.hermes/credentials
```

#### ❌ Yavaş yanıt süreleri

**Çözüm:**
- İnternet bağlantınızı kontrol edin
- Farklı bir model deneyin (küçük = hızlı)
- Ayrıntılı modu aktif edin:
```bash
hermes config set verbose true
```

#### ❌ Kurulum yarıda kalıyor

**Çözüm:**
```bash
# Önceki kurulumu temizleyin
rm -rf ~/.hermes
# Yeniden kurun
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

### Hata Ayıklama İçin Logları Alın:

```bash
# Son logları görüntüleyin
hermes logs --tail 100

# Destek için logları dışa aktarın
hermes logs --export ~/hermes-logs.txt
```

---

## 💰 Fiyatlandırma Detayları

### Mevcut Planlar (değişebilir):

| Plan | Fiyat | Token | Özellikler |
|------|-------|-------|------------|
| Başlangıç | 10$/ay | ~500K | Temel agent özellikleri |
| Pro | 30$/ay | ~2M | Öncelikli erişim, daha hızlı yanıtlar |
| Kurumsal | Özel | Sınırsız | Özel destek, SLA |

### HERMESAGENT Promosyon Kodu ile:

- 10$ değerinde kredi **ÜCRETSİZ**
- Sadece yeni kullanıcılar için
- Sınırlı süreli teklif
- Hesap başına bir kez kullanılabilir

### Token Kullanım Tahminleri:

| Görev | Yaklaşık Token |
|-------|---------------|
| Basit soru | 100-500 |
| Dosya oluşturma | 500-2000 |
| Kod incelemesi | 1000-5000 |
| Araştırma özeti | 2000-10000 |

### Kullanımı İzleyin:

```bash
hermes usage --show
hermes usage --reset
```

---

## ⚡ Performans İpuçları

### Daha Hızlı Yanıtlar:

1. **Basit görevler için küçük modeller seçin**
2. **Önbelleği düzenli temizleyin:**
   ```bash
   hermes cache clear
   ```
3. **Spesifik promptlar kullanın** - net ve öz olun

### Token Tasarrufu:

1. **İsteklerinizde spesifik olun**
2. **Büyük görevleri küçük adımlara bölün**
3. **Bağlamı verimli kullanın** - gereksiz içerik yapıştırmayın

### Önbellek Optimizasyonu:

```bash
# Önbelleği aktif edin
hermes config set cache true

# Önbellek boyutu limiti ayarlayın
hermes config set cache_size 1024
```

### Toplu İşlemler:

Birden fazla komut yerine, mümkün olduğunda birleştirin:

```
# Bunun yerine:
# "A dosyasını oluştur"
# "B dosyasını oluştur"
# "C dosyasını oluştur"

# Şunu kullanın:
"Proje klasöründe A, B ve C olmak üzere üç dosya oluştur ve içeriklerini..."
```

---

## 🔄 Alternatif Kurulum Yöntemleri

### Docker ile Kurulum:

```bash
docker pull nousresearch/hermes-agent:latest
docker run -it nousresearch/hermes-agent
```

### Homebrew (macOS):

```bash
brew tap nousresearch/hermes
brew install hermes-agent
```

### Kaynak Koddan:

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent
pip install -e .
hermes login
```

### Kurulum Yöntemini Doğrulayın:

```bash
hermes --info
```

---

## ❓ Sık Sorulan Sorular (SSS)

### Genel Sorular

**S: Verilerim nerede saklanıyor?**

C: Konuşmalarınız yerel olarak `~/.hermes/conversations/` klasöründe saklanır. API çağrıları Nous Research sunucuları üzerinden işlenir.

**S: Offline çalışır mı?**

C: Hayır, Hermes AI modellerine API çağrıları için internet bağlantısı gerektirir.

**S: Mobil desteği var mı?**

C: Doğrudan yok, ancak mobil terminal uygulamaları üzerinden SSH ile erişebilirsiniz.

**S: Kendi API anahtarlarımı kullanabilir miyim?**

C: Şu anda Hermes Nous Research'ün yönetilen API'sini kullanıyor. Özel API anahtarı desteği gelecekte eklenebilir.

**S: Açık kaynak mı?**

C: İstemci açık kaynak. AI modelleri ve backend tescilli.

**S: Raspberry Pi'de çalıştırabilir miyim?**

C: Evet, ancak performans sınırlı olabilir. 4GB RAM modeli önerilir.

**S: Birden fazla dili destekliyor mu?**

C: Evet, Hermes Türkçe, İspanyolca, Fransızca, Almanca dahil birçok dili destekler.

**S: Verilerimi nasıl yedeklerim?**

C: `~/.hermes/` klasörünü yedekleyin:
```bash
tar -czf hermes-yedek.tar.gz ~/.hermes/
```

**S: Hermes'i nasıl kaldırırım?**

C: Evet:
```bash
rm -rf ~/.hermes
# Gerekirse PATH'ten kaldırın
```

---

## 📞 Destek ve Topluluk

### Resmi Kanallar:

| Platform | Link |
|----------|------|
| Discord | https://discord.gg/nousresearch |
| GitHub | https://github.com/NousResearch/hermes-agent |
| Twitter/X | https://twitter.com/NousResearch |
| Web Sitesi | https://nousresearch.com |

### Yardım Alma:

1. **Bu rehberi kontrol edin** - Çoğu sorun burada anlatılıyor
2. **GitHub Issues'da arama yapın** - Başkası da aynı sorunu yaşamış olabilir
3. **Discord'da sorun** - Aktif topluluk desteği
4. **GitHub Issue açın** - Hatalar ve özellik istekleri için

### Katkıda Bulunma:

- GitHub'da hataları bildirin
- Discord'da özellik önerin
- Dokümantasyona katkıda bulunun
- İş akışlarınızı ve otomasyonlarınızı paylaşın

---

## 📝 Versiyon Geçmişi

| Versiyon | Tarih | Notlar |
|----------|-------|--------|
| Bu Rehber | Mart 2026 | İlk yayınlama |

