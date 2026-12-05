# Araç Kiralama Mobil Uygulaması (React Native)

React Native (Expo) ve Firebase ile geliştirilmiş araç kiralama uygulaması. Kullanıcılar araçları listeleyip detaylarını görebiliyor, favorilere ekleyebiliyor ve kiralama talebi gönderebiliyor. Yönetici, admin paneli üzerinden kiralama taleplerini yönetiyor.

- APK: [Google Drive](https://drive.google.com/file/d/1Hy3VlKMEh7M825PI2vipzb7TCdrTf5Od/view?usp=drive_link)
- Tanıtım videosu: [YouTube](https://www.youtube.com/shorts/4sFBRWOkQbY)

## Özellikler

- Firebase Authentication ile giriş; kullanıcı ve yönetici yetkileri ayrı
- Araç listesi, araç detayı ve kiralama formu
- Favori araçlar
- Kiralama taleplerinin yönetildiği admin paneli
- Araç verilerinin Firebase Functions üzerinden çekilmesi

## Veri yapısı (Cloud Firestore)

| Koleksiyon | İçerik |
|---|---|
| `Users` | Kullanıcı bilgileri |
| `Admins` | Yönetici bilgileri |
| `Cars` | Araç listesi |
| `Reservations` | Kiralama talepleri |
| `Favorites` | Favori araçlar |

## Kullanılan teknolojiler

JavaScript/TypeScript, React Native, Expo, React Navigation, Firebase Authentication, Cloud Firestore, Firebase Functions

## Çalıştırma

```bash
git clone https://github.com/Kadir11511/react-native.git
cd react-native
npm install
npx expo start
```
