# Gizlilik Politikası — Sipora: Su Hatırlatıcı

**Son güncelleme:** 3 Kasım 2026

## 1. Genel Bakış

Sipora: Su Hatırlatıcı ("uygulama"), günlük su tüketiminizi takip etmenize ve düzenli su içmeniz için hatırlatma almanıza yardımcı olan bir mobil uygulamadır. Uygulama **hesap oluşturmanızı gerektirmez** ve tamamen anonim şekilde çalışır. Bu belge, uygulamanın hangi verileri, ne amaçla ve nasıl işlediğini açıklar.

## 2. Kısaca Özet

- Uygulamaya kayıt/giriş yoktur, kimliğinizi tanımlayan bir kullanıcı hesabı oluşturulmaz.
- Girdiğiniz tüm veriler **yalnızca kendi cihazınızda**, yerel depolama alanında (AsyncStorage) tutulur.
- Uygulamanın kendi sunucusu yoktur; geliştirici verilerinize hiçbir şekilde erişemez.
- Tek dış bağlantı, hava durumuna dayalı su önerisi için isteğe bağlı olarak kullanılan OpenWeatherMap sorgusudur.
- Uygulama, Google AdMob aracılığıyla reklam gösterir (banner, geçiş ve isteğe bağlı ödüllü reklam); bu SDK'nın hangi verileri işlediği aşağıda 4. bölümde ayrıntılı açıklanmıştır. Ayrıca çökme (crash) raporlama servisi kullanılmaz.
- Konum izni istenmez; şehir bilgisi yalnızca elle seçtiğiniz takdirde kullanılır.
- Geçmiş ekranındaki isteğe bağlı PDF rapor özelliğini kullanırsanız, rapor cihazınızda oluşturulur ve yalnızca sizin seçtiğiniz uygulama/kişiyle (ör. e-posta, mesajlaşma) paylaşılır; geliştiriciye veya başka bir sunucuya ulaşmaz.
- Ayarlar ekranındaki "Tüm Verileri Sil" seçeneğiyle tüm verilerinizi tek dokunuşla kalıcı olarak silebilirsiniz.

## 3. Cihazınızda Saklanan Veriler

Aşağıdaki bilgiler yalnızca cihazınızda tutulur ve hiçbir sunucuya gönderilmez:

- **Profil bilgileri:** isim, yaş, cinsiyet, boy, kilo, aktivite seviyesi
- **Konum tercihi (manuel):** kurulum sırasında seçtiğiniz ülke/şehir adı (yalnızca hava durumu sorgusu için kullanılır)
- **Uyku/uyanış saatleri**
- **Su tüketim geçmişi:** tarih bazlı içilen su miktarları, eklenen içecekler ve eşdeğerleri
- **Hedefler ve ilerleme:** günlük su hedefi, seri (streak) bilgisi, kazanılan puan/seviye, açılan başarımlar/rozetler
- **Karakter ve görsel tercihler:** seçili karakter, aura/efekt seçimleri
- **Uygulama ayarları:** tema (koyu/açık), dil, ölçü birimi (metrik/emperyal), bildirim sıklığı
- **Bildirim tercihleri ve yerel istatistikler:** hangi bildirimlerin gönderildiği/tıklandığı bilgisi, yalnızca size en uygun hatırlatma saatlerini öğrenmek amacıyla cihazınızda tutulur; hiçbir şekilde dışarı aktarılmaz
- **Onboarding/kurulum durumu:** ilk kurulumu tamamlayıp tamamlamadığınız bilgisi
- **Bildirim teslim kayıtları:** hatırlatmaların güvenilir çalıştığını doğrulamak için hangi hatırlatmanın ne zaman planlandığı/gösterildiği gibi kişisel içerik barındırmayan teknik kayıtlar; yalnızca cihazınızda tutulur ve hiçbir yere gönderilmez

Bu veriler uygulamayı silmeniz veya Ayarlar > "Tüm Verileri Sil" seçeneğini kullanmanız durumunda cihazınızdan tamamen kaldırılır.

## 4. Üçüncü Taraf Servislere Gönderilen Veriler

**OpenWeatherMap API:** Hava durumuna göre su tüketim önerisi sunabilmek için, yalnızca kurulum sırasında veya profil ekranında **siz bir şehir seçtiğinizde**, seçtiğiniz şehir ve ülke adı OpenWeatherMap sunucularına gönderilir. İsim, konum koordinatı veya başka herhangi bir kişisel veri bu istekle birlikte gönderilmez. Şehir seçmezseniz bu istek hiç yapılmaz. OpenWeatherMap'in gizlilik politikası: https://openweathermap.org/privacy-policy

**Google AdMob:** Uygulama, gelirini reklamlarla sağlamak için Google'ın AdMob reklam ağını kullanır (ana ekranın altında bir banner reklam, bazı ekran geçişlerinde tam ekran geçiş reklamı ve isteğe bağlı olarak izlediğinizde bonus puan kazandıran bir ödüllü reklam). AdMob, reklamları göstermek ve ölçmek için reklam kimliği (advertising ID) gibi cihaz tanımlayıcılarını ve genel cihaz/uygulama kullanım bilgilerini işleyebilir. AB/İngiltere/İsviçre bölgesindeki kullanıcılara, reklam SDK'sı başlatılmadan önce Google'ın onaylı bir Kullanıcı Mesajlaşma Platformu (UMP) aracılığıyla bir onay (consent) formu gösterilir; onay vermek zorunlu değildir. ABD'nin bazı eyaletlerindeki kullanıcılara, yürürlükteki eyalet gizlilik yasaları gereğince kişisel bilgilerinin reklam amacıyla satışını/paylaşımını reddetme seçeneği sunulur. Bu mesajların gösterildiği bölgelerde tercihinizi istediğiniz zaman uygulamadaki Ayarlar > "Reklam Gizlilik Seçenekleri" bölümünden değiştirebilirsiniz.

**iOS'ta izleme izni (App Tracking Transparency):** iOS'ta reklam kimliğine (IDFA) yalnızca sistemin gösterdiği izleme izni penceresinde izin verirseniz erişilir. İzin vermezseniz reklamlar kişiselleştirilmeden gösterilir ve uygulamanın tüm özellikleri aynen çalışır. Bu tercihi istediğiniz zaman iPhone'unuzun Ayarlar > Gizlilik ve Güvenlik > İzleme bölümünden değiştirebilirsiniz.

AdMob'un gizlilik politikası: https://policies.google.com/privacy

Bunun dışında uygulama **başka hiçbir sunucuya veri göndermez**; analitik servisi (ör. Google Analytics, Firebase Analytics) veya çökme raporlama servisi (ör. Sentry, Crashlytics) entegre edilmemiştir.

## 5. PDF Rapor Oluşturma ve Paylaşma

Geçmiş ekranında, seçtiğiniz döneme ait su tüketim istatistiklerinizi (içilen miktar, içecek dağılımı, grafikler) içeren bir PDF rapor oluşturabilir ve paylaşabilirsiniz. Bu özellik tamamen isteğe bağlıdır ve yalnızca siz butona bastığınızda çalışır:

- Rapor tamamen **cihazınızda**, çevrimdışı olarak oluşturulur; oluşturma sırasında hiçbir veri bir sunucuya gönderilmez.
- Raporda isim veya başka bir kimlik bilgisi bulunmaz, yalnızca su/içecek istatistikleri yer alır.
- Oluşturulan PDF, cihazınızın yerleşik paylaşım menüsü (Share Sheet) üzerinden yalnızca **sizin seçtiğiniz** uygulama veya kişiyle paylaşılır (ör. e-posta, mesajlaşma uygulaması, dosya kaydetme). Bu paylaşımın hedefi ve sonrası tamamen sizin kontrolünüzdedir; geliştirici bu işlemin bir parçası değildir ve raporu göremez.

## 6. Konum İzni Kullanılmamaktadır

Uygulama cihazınızın GPS/konum servislerine **erişim istemez**. Hava durumu önerisi tamamen, kurulum sırasında veya Profil ekranında elle seçtiğiniz ülke/şehir bilgisine dayanır.

## 7. Bildirim ve Diğer İzinler

Bildirim izni, su içme hatırlatmaları ve kişiselleştirilmiş öneriler göndermek için istenir. Bildirimler tamamen cihazınız üzerinde, yerel olarak zamanlanır; gönderilmeleri için herhangi bir sunucuya bağlantı gerekmez. Android'de bildirimlerin tam zamanında gelebilmesi için "kesin alarm" (exact alarm) izni istenebilir; bu izin yalnızca bildirimlerin zamanlamasıyla ilgilidir ve herhangi bir veri toplamaz.

Uygulama ayrıca, işletim sisteminin izin verdiği ölçüde periyodik olarak kısa süreliğine arka planda çalışıp zamanlanmış hatırlatmaların hâlâ geçerli olduğunu doğrulayan, gerekirse sessizce yeniden zamanlayan bir arka plan görevi kullanır. Bu görev de tamamen cihazınızda çalışır, herhangi bir veri toplamaz veya bir sunucuya göndermez.

iOS'ta işletim sistemi, uygulama içi kısa bildirim seslerini çalabilmemiz için teknik olarak bir mikrofon izni beyanı gerektirebilir. Uygulama **mikrofonunuzu hiçbir şekilde dinlemez, kaydetmez veya kullanmaz** — bu izin yalnızca sistemin ses çalma altyapısıyla ilgili teknik bir gerekliliktir.

## 8. Veri Güvenliği

Su tüketim geçmişiniz, profil bilgileriniz ve diğer uygulama içi verileriniz üçüncü kişilerle paylaşılmaz, satılmaz veya reklam kişiselleştirmesi amacıyla kullanılmaz. Uygulama içi verileriniz cihazınızın yerel depolama alanında saklanır ve uygulama dışına yalnızca yukarıda belirtilen hava durumu sorgusuyla (HTTPS üzerinden), siz PDF raporu paylaştığınızda veya AdMob'un 4. bölümde açıklanan reklam gösterimi/ölçümü amacıyla çıkar.

## 9. Verilerinizin Kontrolü

- Profil bilgilerinizi istediğiniz zaman Profil ekranından güncelleyebilirsiniz.
- Ayarlar ekranındaki **"Tüm Verileri Sil"** seçeneğiyle, uygulamaya kayıtlı tüm verileri (geçmiş, profil, ayarlar, başarımlar dahil) kalıcı olarak silebilirsiniz.
- Uygulamayı cihazınızdan kaldırmanız (uninstall) tüm yerel verileri de kaldırır.

## 10. Çocukların Gizliliği

Uygulama 13 yaş altı çocuklara yönelik olarak tasarlanmamıştır ve bu yaş grubundan bilerek veri toplanmaz. Uygulama zaten yalnızca cihaz üzerinde çalıştığından ve herhangi bir kayıt/hesap sistemi bulunmadığından, kullanıcıya özel bir veri sunucuya iletilmez.

## 11. Uluslararası Kullanıcılar

Uygulama farklı ülkelerden kullanıcılar tarafından kullanılabilir. Verileriniz cihazınızda kaldığı için, bu veriler için bir ülkeler arası aktarım söz konusu değildir. Yalnızca hava durumu sorgusu, seçtiğiniz şehir/ülke bilgisiyle OpenWeatherMap'in sunucularına ulaşır.

## 12. Değişiklikler

Bu politikayı zaman zaman güncelleyebiliriz. Önemli değişikliklerde uygulama içinde bilgilendirme yapılacak ve bu sayfanın üst kısmındaki "Son güncelleme" tarihi güncellenecektir.

## 13. İletişim

Gizlilik politikasıyla ilgili sorularınız için: **info@velnexalabs.com**

---

# Privacy Policy — Sipora: Water Reminder

**Last updated:** November 3, 2026

## 1. Overview

Sipora: Water Reminder ("the app") helps you track your daily water intake and reminds you to drink water regularly. The app **does not require account creation** and operates entirely anonymously. This document explains what data the app processes, why, and how.

## 2. Quick Summary

- There is no sign-up or login; no user account that identifies you is ever created.
- Everything you enter is stored **only on your own device**, in local storage (AsyncStorage).
- The app has no backend server of its own; the developer never has access to your data.
- The only outside connection is an optional OpenWeatherMap query used for weather-based water recommendations.
- The app shows ads through Google AdMob (banner, interstitial and optional rewarded ads); what data this SDK processes is detailed in Section 4 below. No crash-reporting service is used.
- Location permission is never requested; city information is only used if you select it manually.
- If you use the optional PDF report feature on the History screen, the report is generated on your device and shared only with the app/contact **you** choose (e.g. email, messaging); it never reaches the developer or any server.
- You can permanently erase all your data at any time with the "Delete All Data" option in Settings.

## 3. Data Stored on Your Device

The following information is stored only on your device and is never sent to any server:

- **Profile information:** name, age, gender, height, weight, activity level
- **Manually selected location:** the country/city you chose during setup (used only for the weather query)
- **Sleep/wake times**
- **Water consumption history:** date-based amounts consumed, logged drinks and their water equivalents
- **Goals and progress:** daily water goal, streak data, earned points/level, unlocked achievements/badges
- **Character and appearance preferences:** selected character, aura/effect choices
- **App settings:** theme (dark/light), language, unit system (metric/imperial), notification frequency
- **Notification preferences and local statistics:** which reminders were sent/tapped, kept on-device solely to learn the reminder times that work best for you; this is never exported anywhere
- **Onboarding/setup status:** whether you've completed the initial setup
- **Notification delivery records:** technical records with no personal content (such as when each reminder was scheduled or shown), used only to verify that reminders work reliably; kept on your device and never sent anywhere

This data is completely removed from your device if you uninstall the app or use Settings > "Delete All Data."

## 4. Data Sent to Third-Party Services

**OpenWeatherMap API:** To provide weather-based water recommendations, only when **you select a city** — during onboarding or on the Profile screen — is the chosen city and country name sent to OpenWeatherMap's servers. No name, GPS coordinates, or any other personal data is sent with this request. If you don't select a city, this request is never made. OpenWeatherMap's privacy policy: https://openweathermap.org/privacy-policy

**Google AdMob:** The app uses Google's AdMob ad network to generate revenue (a banner ad at the bottom of the home screen, full-screen interstitial ads at some screen transitions, and an optional rewarded ad that grants bonus points when watched). AdMob may process device identifiers such as the advertising ID, along with general device/app usage information, to serve and measure ads. Users in the EEA/UK/Switzerland are shown a consent form through Google's certified User Messaging Platform (UMP) before the ad SDK is initialized; consenting is not mandatory. Users in certain U.S. states are offered the option to opt out of the sale/sharing of their personal information for advertising, as required by applicable state privacy laws. In regions where these messages are shown, you can change your choice at any time in the app under Settings > "Ad Privacy Options".

**Tracking permission on iOS (App Tracking Transparency):** On iOS, the advertising identifier (IDFA) is accessed only if you allow it in the system tracking prompt. If you decline, ads are shown without personalization and every feature of the app keeps working. You can change this at any time in your iPhone's Settings > Privacy & Security > Tracking.

AdMob's privacy policy: https://policies.google.com/privacy

Aside from this, the app **sends no data to any other server**: no analytics service (e.g. Google Analytics, Firebase Analytics) and no crash-reporting service (e.g. Sentry, Crashlytics) is integrated.

## 5. PDF Report Generation and Sharing

On the History screen, you can generate and share a PDF report containing your water-intake statistics for a selected period (amount consumed, drink breakdown, charts). This feature is entirely optional and only runs when you tap the button:

- The report is generated **entirely on your device**, offline; no data is sent to any server during generation.
- The report contains no name or other identifying information — only water/drink statistics.
- The generated PDF is shared through your device's built-in share sheet, only with the app or contact **you** choose (e.g. email, a messaging app, saving to files). What happens after that is entirely under your control; the developer is not part of this process and never sees the report.

## 6. No Location Permission Is Used

The app never requests access to your device's GPS/location services. Weather-based recommendations rely entirely on the country/city you select manually during onboarding or on the Profile screen.

## 7. Notification and Other Permissions

Notification permission is requested to send water-drinking reminders and personalized suggestions. Notifications are scheduled entirely on your device and require no server connection to be delivered. On Android, an "exact alarm" permission may be requested so reminders arrive precisely on time; this permission only affects notification scheduling and does not collect any data.

The app also uses a background task that, as permitted by the operating system, periodically runs briefly to verify that scheduled reminders are still in place and silently reschedules them if not. This task also runs entirely on your device and neither collects nor sends any data to a server.

On iOS, the operating system may technically require a microphone permission declaration so the app can play short in-app notification sounds. The app **never listens to, records, or otherwise uses your microphone** — this permission is purely a technical requirement of the system's audio-playback framework.

## 8. Data Security

Your water-intake history, profile information, and other in-app data are never shared with third parties, sold, or used for ad personalization. Your in-app data is stored in your device's local storage, and the only things that ever leave the app are the weather query described above (sent over HTTPS), a PDF report you choose to share, or AdMob's ad serving/measurement described in Section 4.

## 9. Controlling Your Data

- You can update your profile information at any time from the Profile screen.
- The **"Delete All Data"** option in Settings permanently erases everything stored by the app (history, profile, settings, achievements, and more).
- Uninstalling the app also removes all locally stored data.

## 10. Children's Privacy

The app is not directed at children under the age of 13, and we do not knowingly collect data from this age group. Since the app runs entirely on-device and has no account system, no user-identifying data is ever transmitted regardless of the user's age.

## 11. International Users

The app can be used by people in different countries. Because your data stays on your device, no cross-border data transfer of your personal information takes place. Only the weather query — containing the city/country you selected — reaches OpenWeatherMap's servers.

## 12. Changes

We may update this policy from time to time. Significant changes will be announced within the app, and the "Last updated" date at the top of this page will be revised accordingly.

## 13. Contact

For any questions about this privacy policy: **info@velnexalabs.com**
