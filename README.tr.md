# Notlok

Notlok, macOS ve Windows'ta toplantıları, dersleri ve sesli notları bilgisayarınızda yazıya döker. Mikrofonla sistem sesini birleştirdiği için görüşmenin iki tarafını da aynı metinden takip edebilirsiniz. Metni kopyalayabilir veya yerel ya da uzak bir modelle özetleyebilirsiniz.

[2.0.6 sürümünü indir](https://github.com/ssilistre/Notlok/releases/tag/v2.0.6) · [3.0'ı kaynaktan derle](#kaynaktan-derleme) · [English](README.md)

**Hangi sürümü seçmeliyim?** 2.0.6'nın ücretsiz sürümünde her kayıt bir dakikayla sınırlı. Geçmiş ve AI raporları için Premium gerekiyor. [Henüz yayımlanmamış 3.0 sürümü](CHANGELOG.md) bu kısıtlamaları kaldırıyor. Aşağıdaki özellikleri kullanmak için 3.0'ı kaynak koddan derleyin.

| Sistem | 2.0.6 kurulum dosyası |
| --- | --- |
| Apple Silicon işlemcili Mac, macOS 13 ve üzeri | [Disk görüntüsü (.dmg)](https://github.com/ssilistre/Notlok/releases/download/v2.0.6/Notlok_2.0.6_aarch64.dmg) |
| Windows 10 veya 11, 64 bit (x64) | [Kurulum sihirbazı (.exe)](https://github.com/ssilistre/Notlok/releases/download/v2.0.6/Notlok_2.0.6_x64-setup.exe) veya [kurulum paketi (.msi)](https://github.com/ssilistre/Notlok/releases/download/v2.0.6/Notlok_2.0.6_x64_en-US.msi) |

<details>
<summary>macOS paketini açarken “uygulama hasarlı” uyarısı</summary>

macOS uygulaması Apple'ın noter onayından geçmedi. macOS, Notlok'un hasarlı olduğunu söylüyorsa önce dosyayı nereden indirdiğinizi kontrol edin. Aşağıdaki komut, Uygulamalar klasöründeki Notlok'tan karantina işareti dahil tüm genişletilmiş öznitelikleri kaldırır. Yalnızca yüklediğiniz kopyaya güveniyorsanız bir kez çalıştırın.

```sh
xattr -cr /Applications/Notlok.app
```

</details>

## 3.0 ile ilk kaydınız

<p>
  <img src="docs/record-tr.jpg" width="49%" alt="Kayıt ekranında sürüm planlama toplantısı sürerken beliren metin" />
  <img src="docs/history-tr.jpg" width="49%" alt="Geçmiş ekranında toplantı metni, özet, kararlar ve yapılacak iki iş" />
</p>

1. **Konuşma tanıma modelini indirin.** İlk ekranda Notlok, 574 MB boyutundaki **Large v3 Turbo (compact)** modelini önerir. Model belleğe yüklendiğinde kayıt düğmesi etkinleşir. [Whisper](https://github.com/ggerganov/whisper.cpp) konuşmayı çevrimdışı yazıya döker. Bunun için hesap veya AI sunucusu gerekmez.
2. **Ses kaynağını seçin.** Mikrofona erişim izni verin ve **Ayarlar** ekranından mikrofonunuzu seçin. **Sistem sesini de kaydet** seçeneğini görüşmeler için açık tutun, sesli not alırken kapatın. macOS'ta sistem sesi için Ekran Kaydı izni gerekir. İzni verdikten sonra Notlok'u yeniden açın.
3. **Kaydı başlatın.** “Kayıt ekranını sadeleştirmeye karar verdik. Test planı cuma günü hazır olacak.” diyerek deneyin. Metin yaklaşık 20 saniyede bir ekrana gelir. Kısa bir not için beklemeniz gerekmez. **Kaydı durdur** düğmesine bastığınızda son bölüm de yazıya dökülür.
4. **Metni kopyalayın** veya daha sonra **Geçmiş** sekmesinden açın. Notlok metnin her yeni bölümünü diske kaydeder. Ses yalnızca bellekte işlendiği için sonradan dinleyebileceğiniz bir ses dosyası oluşmaz.

**Ayarlar**'da konuşma dilini Türkçe ya da İngilizce olarak ayarlayabilir veya otomatik dil algılamayı açabilirsiniz. Arayüz Türkçe ve İngilizcedir. Açık ya da koyu temayı seçebilir veya sistem temasını kullanabilirsiniz.

<details>
<summary>Yedi Whisper modelinin indirme boyutları</summary>

| Model | İndirme |
| --- | --- |
| Tiny | 77 MB |
| Base | 147 MB |
| Small | 487 MB |
| Large v3 Turbo (compact, sıkıştırılmış) | 574 MB |
| Medium | 1,5 GB |
| Large v3 Turbo | 1,6 GB |
| Large v3 | 3,1 GB |

Daha küçük bir dosyayla başlamak için **Diğer modeller** üzerinden **Tiny**'yi seçin. Notlok seçtiğiniz modelleri [Hugging Face'teki ggerganov/whisper.cpp deposundan](https://huggingface.co/ggerganov/whisper.cpp) indirip uygulama verileri içindeki `models` klasörüne kaydeder.

</details>

## Metinden rapor oluşturma

Rapor oluşturmak isteğe bağlıdır. Whisper konuşmayı yazıya döker. Rapor istediğinizde ikinci bir model bu metni işler.

1. **Ayarlar**'da bir sunucu seçin ve gerekiyorsa API anahtarını kaydedin. Yerel sunucu kullanacaksanız sunucuyu başlatıp bir model yükleyin.
2. Listeden bir model seçin. Liste boşsa modelin kimliğini yazın. Sunucu adresini değiştirdiğinizde modeli yeniden seçmeniz gerekir.
3. Örnekteki test planının ne zamana yetişmesi gerektiğini görmek için **Yapılacaklar** seçeneğini kullanın. Kararlar için **Toplantı özeti**, ders kaydı için **Ders notu** seçeneğini deneyin. Talimatı düzenleyebilirsiniz.
4. Kaydı açıp **Rapor oluştur** düğmesine basın. Paylaşmadan önce raporu kayıt metniyle karşılaştırın.

| Sunucu | Adres | API anahtarı |
| --- | --- | --- |
| Ollama | `http://localhost:11434/v1` | İsteğe bağlı |
| LM Studio | `http://localhost:1234/v1` | İsteğe bağlı |
| OpenRouter | `https://openrouter.ai/api/v1` | Gerekli |
| Google Gemini | `https://generativelanguage.googleapis.com/v1beta/openai` | Gerekli |

OpenAI Chat Completions API'sini destekleyen başka bir sunucunun temel adresini de girebilirsiniz. Uzak sunucular için HTTPS gerekir. Düz HTTP yalnızca `localhost` veya geri döngü adresleriyle çalışır.

## Verileriniz nereye gider?

- **Kayıtlar.** Ses bellekte işlenir. Metinler ve raporlar uygulamanın veri klasöründeki `history.json` dosyasında saklanır. **Geçmiş** sekmesinde tek bir kaydı silebilir veya **Tümünü sil** seçeneğini kullanabilirsiniz.
- **Raporlar.** **Rapor oluştur** düğmesine bastığınızda Notlok metni ve talimatı seçtiğiniz sunucuya gönderir. Metnin bilgisayarınızda kalması için aynı bilgisayarda çalışan bir model seçin.
- **API anahtarları.** Notlok anahtarları macOS Anahtar Zinciri'ne veya Windows Kimlik Bilgileri Yöneticisi'ne kaydeder. 3.0 ilk açılışta 2.x sürümündeki geçmişi ve anahtarları içe aktarır.
- **Diğer bağlantılar.** Notlok konuşma tanıma modellerini Hugging Face'ten indirir. Model listesi için ayarladığınız sunucuya, sürüm kontrolü için GitHub'a bağlanır.

## Kaynaktan derleme

Node.js 22 ve kararlı Rust sürümünü kurun. macOS'ta ayrıca Xcode komut satırı araçları, Windows'ta MSVC derleme araçları, CMake ve LLVM gerekir. Şu komutları deponun kök dizininde çalıştırın.

```sh
npm ci
npm run tauri dev
```

Kurulum dosyasını üretmek için `npm run tauri build` çalıştırın.

<details>
<summary>Geliştirme, denetimler ve sürüm çıkarma</summary>

[React arayüzünün](src/) [testleri](tests/) Vitest ile çalışır. [Rust çekirdeğindeki](src-tauri/core/) ses karıştırma, geçmiş, model seçimi ve rapor isteklerini [test etmek](src-tauri/core/tests/) için ses donanımı gerekmez. [Tauri uygulaması](src-tauri/src/) sistem sesini yakalamak için macOS'ta [Swift köprüsünü](src-tauri/swift/), Windows'ta WASAPI geri döngüsünü kullanır.

Biçim, Clippy, TypeScript ve Biome denetimleri için `make olc` çalıştırın. Pull request açmadan önce Rust ve arayüz testleriyle arayüz derlemesini de içeren tam denetimi çalıştırın.

```sh
make qa                # Docker ile
make qa RUST= NODE=    # Yerel Rust ve Node.js ile
```

[GitHub Actions](.github/workflows/build.yml) her pull request için masaüstü uygulamasını macOS ve Windows'ta derler. Proje sorumluları [prepare-release.sh](prepare-release.sh) ile sürüm numaralarını günceller, commit ve etiket oluşturur. Sürüm etiketi gönderilince kurulum dosyaları taslak bir sürüme eklenir. Disk görüntüsünü [notarize.sh](notarize.sh) ile noter onayından geçirmek için Apple geliştirici hesabı gerekir.

</details>

Hata bildirebilir veya pull request açabilirsiniz. Notlok'un kaynak kodu [MIT lisansı](LICENSE) ile sunulur.
