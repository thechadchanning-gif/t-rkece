# HandheldCompanion-TR

Handheld Companion için Türkçe arayüz katkı paketi (topluluk çevirisi).

## Önemli durum

Bu depo, **hazır ve doğrulanmış bir kurulum/yama değildir**. Handheld Companion'ın kaynak koduna Türkçe kaynak dosyası ekleyen bir başlangıç paketidir. Tek başına kurulu `HandheldCompanion.exe` dosyasını Türkçeleştirmez. Uygulamanın dil seçicisinde `tr-TR` seçeneğinin görünmesi için kaynak kodda dil seçimi/ayar listesine de eklenmesi ve projenin yeniden derlenmesi gerekir.

Bu ayrım önemli: Sadece bir `.resx` dosyasını kurulu klasöre kopyalamak .NET uygulamasında dili etkinleştirmez. Bu nedenle paket, orijinal uygulamanın dosyalarını değiştirmez ve cihazına sürücü/servis yüklemez.

## İçerik

- `HandheldCompanion/Properties/Resources.tr-TR.resx`: İlk Türkçe çeviri dizeleri. Çevrilmemiş anahtarlar uygulamanın varsayılan İngilizce kaynaklarından geri düşer.
- `TRANSLATION_STATUS.md`: Kapsam ve eksik işler.
- `scripts/`: Kaynak depoya ekleme için yardımcı PowerShell betiği.

## Kaynak koduna ekleme

1. Handheld Companion kaynak kodunu kendi GitHub hesabına fork et.
2. Bu depodaki `Resources.tr-TR.resx` dosyasını kaynak projedeki `HandheldCompanion/Properties/` klasörüne kopyala.
3. `HandheldCompanion.csproj` içinde `Resources.fr-FR.resx` ve `Resources.ja-JP.resx` kaynaklarının tanımlandığı `ItemGroup` yapısına `Resources.tr-TR.resx` için aynı biçimde bir `EmbeddedResource` girdisi ekle.
4. Dil seçimi kodunda `tr-TR` kültürünü ve görünen ad olarak `Türkçe` seçeneğini ekle. Bu adım mevcut kaynak dosyasını tek başına eklemekten ayrıdır ve upstream kod yapısına göre uyarlanmalıdır.
5. Derleyip test ettikten sonra upstream projeye Pull Request aç.

## ROG Xbox Ally RC73YA

Upstream proje README'si XBOX ROG Ally ailesini desteklenen cihazlar arasında listeliyor. Bu çeviri paketi cihaz sürücülerini veya performans ayarlarını değiştirmez. Önce uygulamanın kendi sürümü ve cihaz desteği kontrol edilmelidir.

## Güvenlik

- Kurulu uygulama dosyalarını otomatik yamalamaz.
- Yönetici izni istemez.
- Sürücü kurmaz, servis değiştirmez, BIOS/EC ayarlarına dokunmaz.
- Derlenmiş ve imzalanmış bir kurulum dosyası içermez.

## Kaynaklar

- https://github.com/Valkirie/HandheldCompanion
- https://github.com/Valkirie/HandheldCompanion/blob/main/README.md
