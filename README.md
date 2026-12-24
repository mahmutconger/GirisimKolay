# GirişimKolay

Türkiye'de iş kurmak isteyenler için yapay zekâ destekli danışmanlık uygulaması. Kullanıcı şirket kuruluşu, vergi, SGK, KOSGEB destekleri ve e-ticaret hakkında soru sorar, görüşmesinden kişisel bir yol haritası raporu alır.

Kotlin Multiplatform ile geliştirilen prototipte iş mantığı ortaktır. Android arayüzü Jetpack Compose, iOS arayüzü SwiftUI kullanır.

## Özellikler

- **Yapay zekâ danışmanı:** Gemini ile normal, yol haritası ve derin araştırma sohbet modları. Oturumlar Firestore'da saklanır.
- **Yol haritası raporu:** Sohbetten PDF oluşturulur ve Firebase Storage'a kaydedilir.
- **Girişimci profili:** İş fikri, sektör ve finansman ihtiyacı gibi bilgiler sohbetten çıkarılır.
- **Hesap:** Firebase Authentication ile kayıt ve giriş.

## Projenin durumu

| Bölüm | Durum |
|---|---|
| Android: hesap, profil, sohbet, yol haritası | Firebase'e bağlı |
| Haber akışı, takvim, analiz, topluluk | Örnek veriyle çalışır |
| iOS | Ekranlar hazır, ortak modülün Xcode bağlantısı tamamlanmadı |

## Proje yapısı

| Klasör | İçerik |
|---|---|
| `androidApp` | Compose ekranları, ViewModel'ler ve Firebase veri kaynakları |
| `iosApp` | SwiftUI ekranları |
| `sharedLogic` | Ortak modeller, repository arayüzleri, use case'ler ve örnek veri |
| `functions` | Gemini çağrılarını ve PDF üretimini yapan Cloud Functions (TypeScript) |
| `docs` | Yayına alma rehberi |

**Teknolojiler:** Kotlin Multiplatform, Jetpack Compose, SwiftUI, Koin, Coroutines, Firebase (Auth, Firestore, Functions, Storage), TypeScript, Gemini API

## Kurulum

Gereksinimler: Android Studio, Android SDK 36, Node.js 20 ve Firebase CLI. iOS için Xcode gerekir.

```bash
make functions-install
make functions-build
make dev    # Firebase emülatörleri
```

Android uygulamasını emülatörlere bağlayarak derle:

```bash
./gradlew :androidApp:assembleDebug -PuseFirebaseEmulators=true
```

Gemini anahtarı istemcide tutulmaz, `GEMINI_API_KEY` adıyla Cloud Functions gizli değişkeni olarak tanımlanır.

Ayrıntılar: [Yayına alma rehberi](docs/firebase-native-release-guide.md) · [iOS entegrasyon notları](iosApp/iOS_INTEGRATION_NOTES.md)

## Testler

```bash
./gradlew :sharedLogic:testAndroidHostTest
./gradlew :sharedLogic:iosSimulatorArm64Test
```
