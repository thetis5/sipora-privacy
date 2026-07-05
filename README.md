# Gizlilik Politikası — Sipora: Su Hatırlatıcı

**Son güncelleme:** 5 Temmuz 2026

## 1. Genel Bakış

Sipora: Su Hatırlatıcı ("uygulama"), günlük su tüketiminizi takip etmenize ve düzenli su içmeniz için hatırlatma almanıza yardımcı olan bir mobil uygulamadır. Uygulama **hesap oluşturmanızı gerektirmez** ve tamamen anonim şekilde çalışır. Bu belge, uygulamanın hangi verileri, ne amaçla ve nasıl işlediğini açıklar.

## 2. Kısaca Özet

- Uygulamaya kayıt/giriş yoktur, kimliğinizi tanımlayan bir kullanıcı hesabı oluşturulmaz.
- Girdiğiniz tüm veriler **yalnızca kendi cihazınızda**, yerel depolama alanında (AsyncStorage) tutulur.
- Uygulamanın kendi sunucusu yoktur; geliştirici verilerinize hiçbir şekilde erişemez.
- Tek dış bağlantı, hava durumuna dayalı su önerisi için isteğe bağlı olarak kullanılan OpenWeatherMap sorgusudur.
- Reklam, üçüncü taraf analitik/izleme SDK'sı veya çökme (crash) raporlama servisi kullanılmaz.
- Konum izni istenmez; şehir bilgisi yalnızca elle seçtiğiniz takdirde kullanılır.
- Ayarlar ekranındaki "Tüm Verileri Sil" seçeneğiyle tüm verilerinizi tek dokunuşla kalıcı olarak silebilirsiniz.

## 3. Cihazınızda Saklanan Veriler

Aşağıdaki bilgiler yalnızca cihazınızda tutulur ve hiçbir sunucuya gönderilmez:

- **Profil bilgileri:** isim, yaş, cinsiyet, boy, kilo, aktivite seviyesi
- **Konum tercihi (manuel):** kurulum sırasında seçtiğiniz ülke/şehir adı (yalnızca hava durumu sorgusu için kullanılır)
- **Uyku/uyanış saatleri**
- **Su tüketim geçmişi:** tarih bazlı içilen su miktarları, eklenen içecekler ve eşdeğerleri
- **Hedefler ve ilerleme:** günlük su hedefi, seri (streak) bilgisi, kazanılan puan/seviye, açılan başarımlar/rozetler
- **Karakter ve görsel tercihler:** seçili karakter, aura/efekt seçimleri
- **Uygulama ayarları:** tema (koyu/açık), dil, ölçü birimi (metrik/emperyal), bildirim sesi ve sıklığı, Gece Modu saatleri
- **Bildirim tercihleri ve yerel istatistikler:** hangi bildirimlerin gönderildiği/tıklandığı bilgisi, yalnızca size en uygun hatırlatma saatlerini öğrenmek amacıyla cihazınızda tutulur; hiçbir şekilde dışarı aktarılmaz
- **Onboarding/kurulum durumu:** ilk kurulumu tamamlayıp tamamlamadığınız bilgisi

Bu veriler uygulamayı silmeniz veya Ayarlar > "Tüm Verileri Sil" seçeneğini kullanmanız durumunda cihazınızdan tamamen kaldırılır.

## 4. Üçüncü Taraf Servislere Gönderilen Veriler

**OpenWeatherMap API:** Hava durumuna göre su tüketim önerisi sunabilmek için, yalnızca kurulum sırasında veya profil ekranında **siz bir şehir seçtiğinizde**, seçtiğiniz şehir ve ülke adı OpenWeatherMap sunucularına gönderilir. İsim, konum koordinatı veya başka herhangi bir kişisel veri bu istekle birlikte gönderilmez. Şehir seçmezseniz bu istek hiç yapılmaz. OpenWeatherMap'in gizlilik politikası: https://openweathermap.org/privacy-policy

Bunun dışında uygulama **hiçbir sunucuya veri göndermez**; reklam ağı, analitik servisi (ör. Google Analytics, Firebase Analytics) veya çökme raporlama servisi (ör. Sentry, Crashlytics) entegre edilmemiştir.

## 5. Konum İzni Kullanılmamaktadır

Uygulama cihazınızın GPS/konum servislerine **erişim istemez**. Hava durumu önerisi tamamen, kurulum sırasında veya Profil ekranında elle seçtiğiniz ülke/şehir bilgisine dayanır.

## 6. Bildirim İzni

Bildirim izni, su içme hatırlatmaları ve kişiselleştirilmiş öneriler göndermek için istenir. Bildirimler tamamen cihazınız üzerinde, yerel olarak zamanlanır; gönderilmeleri için herhangi bir sunucuya bağlantı gerekmez. Android'de bildirimlerin tam zamanında gelebilmesi için "kesin alarm" (exact alarm) izni istenebilir; bu izin yalnızca bildirimlerin zamanlamasıyla ilgilidir ve herhangi bir veri toplamaz.

## 7. Veri Güvenliği

Tüm uygulama verileri cihazınızın yerel depolama alanında saklanır ve uygulama dışına yalnızca yukarıda belirtilen hava durumu sorgusuyla (HTTPS üzerinden) çıkar. Verileriniz üçüncü kişilerle paylaşılmaz, satılmaz veya reklam amacıyla kullanılmaz.

## 8. Verilerinizin Kontrolü

- Profil bilgilerinizi istediğiniz zaman Profil ekranından güncelleyebilirsiniz.
- Ayarlar ekranındaki **"Tüm Verileri Sil"** seçeneğiyle, uygulamaya kayıtlı tüm verileri (geçmiş, profil, ayarlar, başarımlar dahil) kalıcı olarak silebilirsiniz.
- Uygulamayı cihazınızdan kaldırmanız (uninstall) tüm yerel verileri de kaldırır.

## 9. Çocukların Gizliliği

Uygulama 13 yaş altı çocuklara yönelik olarak tasarlanmamıştır ve bu yaş grubundan bilerek veri toplanmaz. Uygulama zaten yalnızca cihaz üzerinde çalıştığından ve herhangi bir kayıt/hesap sistemi bulunmadığından, kullanıcıya özel bir veri sunucuya iletilmez.

## 10. Uluslararası Kullanıcılar

Uygulama farklı ülkelerden kullanıcılar tarafından kullanılabilir. Verileriniz cihazınızda kaldığı için, bu veriler için bir ülkeler arası aktarım söz konusu değildir. Yalnızca hava durumu sorgusu, seçtiğiniz şehir/ülke bilgisiyle OpenWeatherMap'in sunucularına ulaşır.

## 11. Değişiklikler

Bu politikayı zaman zaman güncelleyebiliriz. Önemli değişikliklerde uygulama içinde bilgilendirme yapılacak ve bu sayfanın üst kısmındaki "Son güncelleme" tarihi güncellenecektir.

## 12. İletişim

Gizlilik politikasıyla ilgili sorularınız için: **ahmetsametyilmaz53@gmail.com**

---

# Privacy Policy — Sipora: Water Reminder

**Last updated:** July 5, 2026

## 1. Overview

Sipora: Water Reminder ("the app") helps you track your daily water intake and reminds you to drink water regularly. The app **does not require account creation** and operates entirely anonymously. This document explains what data the app processes, why, and how.

## 2. Quick Summary

- There is no sign-up or login; no user account that identifies you is ever created.
- Everything you enter is stored **only on your own device**, in local storage (AsyncStorage).
- The app has no backend server of its own; the developer never has access to your data.
- The only outside connection is an optional OpenWeatherMap query used for weather-based water recommendations.
- No ads, no third-party analytics/tracking SDKs, and no crash-reporting service are used.
- Location permission is never requested; city information is only used if you select it manually.
- You can permanently erase all your data at any time with the "Delete All Data" option in Settings.

## 3. Data Stored on Your Device

The following information is stored only on your device and is never sent to any server:

- **Profile information:** name, age, gender, height, weight, activity level
- **Manually selected location:** the country/city you chose during setup (used only for the weather query)
- **Sleep/wake times**
- **Water consumption history:** date-based amounts consumed, logged drinks and their water equivalents
- **Goals and progress:** daily water goal, streak data, earned points/level, unlocked achievements/badges
- **Character and appearance preferences:** selected character, aura/effect choices
- **App settings:** theme (dark/light), language, unit system (metric/imperial), notification sound and frequency, Night Mode hours
- **Notification preferences and local statistics:** which reminders were sent/tapped, kept on-device solely to learn the reminder times that work best for you; this is never exported anywhere
- **Onboarding/setup status:** whether you've completed the initial setup

This data is completely removed from your device if you uninstall the app or use Settings > "Delete All Data."

## 4. Data Sent to Third-Party Services

**OpenWeatherMap API:** To provide weather-based water recommendations, only when **you select a city** — during onboarding or on the Profile screen — is the chosen city and country name sent to OpenWeatherMap's servers. No name, GPS coordinates, or any other personal data is sent with this request. If you don't select a city, this request is never made. OpenWeatherMap's privacy policy: https://openweathermap.org/privacy-policy

Aside from this, the app **sends no data to any server**: no ad network, no analytics service (e.g. Google Analytics, Firebase Analytics), and no crash-reporting service (e.g. Sentry, Crashlytics) is integrated.

## 5. No Location Permission Is Used

The app never requests access to your device's GPS/location services. Weather-based recommendations rely entirely on the country/city you select manually during onboarding or on the Profile screen.

## 6. Notification Permission

Notification permission is requested to send water-drinking reminders and personalized suggestions. Notifications are scheduled entirely on your device and require no server connection to be delivered. On Android, an "exact alarm" permission may be requested so reminders arrive precisely on time; this permission only affects notification scheduling and does not collect any data.

## 7. Data Security

All app data is stored in your device's local storage. The only data that ever leaves the app is the weather query described above, sent over HTTPS. Your data is never shared with third parties, sold, or used for advertising.

## 8. Controlling Your Data

- You can update your profile information at any time from the Profile screen.
- The **"Delete All Data"** option in Settings permanently erases everything stored by the app (history, profile, settings, achievements, and more).
- Uninstalling the app also removes all locally stored data.

## 9. Children's Privacy

The app is not directed at children under the age of 13, and we do not knowingly collect data from this age group. Since the app runs entirely on-device and has no account system, no user-identifying data is ever transmitted regardless of the user's age.

## 10. International Users

The app can be used by people in different countries. Because your data stays on your device, no cross-border data transfer of your personal information takes place. Only the weather query — containing the city/country you selected — reaches OpenWeatherMap's servers.

## 11. Changes

We may update this policy from time to time. Significant changes will be announced within the app, and the "Last updated" date at the top of this page will be revised accordingly.

## 12. Contact

For any questions about this privacy policy: **ahmetsametyilmaz53@gmail.com**
