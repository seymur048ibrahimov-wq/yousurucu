# YouTaxi Sürücü — Google Play və App Store-a çıxarış

| | |
|---|---|
| Tətbiq adı | **YouTaxi Sürücü** |
| Android paket ID | `az.goroute.youtaxi.surucu` (müştəri tətbiqi: `az.goroute.youtaxi`) |
| Ünvan (GitHub Pages) | `https://seymur048ibrahimov-wq.github.io/yousurucu/` |
| Firebase layihəsi | `bkaugo` |
| Developer hesabı | GO ROUTE MMC (D-U-N-S nömrəsi var) |

## 1. Firebase (bir dəfə)
Ümumi quraşdırma **youtaxi** reposundakı `README.md` faylındadır: qaydalar, admin, Functions və Epoint. Bu tətbiq üçün əlavə olaraq bunu yoxlayın: **Authentication → Authorized domains** siyahısında `seymur048ibrahimov-wq.github.io` olmalıdır.

## 2. Google Play (PWABuilder / TWA)
1. Repo → **Settings → Pages → Deploy from branch → main / (root)**.
2. https://www.pwabuilder.com saytına `https://seymur048ibrahimov-wq.github.io/yousurucu/` ünvanını yazın, sonra **Package for stores → Android** seçin.
   - Package ID: `az.goroute.youtaxi.surucu`. App name: `YouTaxi Sürücü`.
   - Signing key: **Create new**. Açar faylını və parolu mütləq saxlayın: onsuz yeniləmə yükləmək olmur.
   - **Location delegation: ON**. Notifications: ON. Display: standalone. Orientation: portrait.
3. Zip faylının içindəki `assetlinks.json` faylını açın. **Digital Asset Links faylı domenin kökündə olmalıdır**, repo qovluğunda işləmir:
   - GitHub-da `seymur048ibrahimov-wq.github.io` adlı repo yaradın.
   - İçinə `.well-known/assetlinks.json` və boş `.nojekyll` faylı qoyun.
   - Bütün tətbiqlərin (YouTaxi, YouTaxi Sürücü, GO ROUTE tətbiqləri) SHA-256 barmaq izlərini **bir massivdə** yazın.
   - Play Console-da **App signing** səhifəsindəki SHA-256 barmaq izini də əlavə edin.
   - Yazmasanız, tətbiqin yuxarısında brauzer zolağı görünəcək.
4. Play Console → **Create app** → `.aab` faylını **Internal testing** bölməsinə yükləyin, sonra Production-a keçirin.
5. **Store listing:**
   - ikon: `store/playstore-icon-512.png`
   - feature graphic: `store/feature-graphic-1024x500.png`
   - telefon ekranlarından ən azı 2 şəkil
6. **App content** bölməsi:
   - **Privacy policy:** `https://seymur048ibrahimov-wq.github.io/yousurucu/privacy-policy.html`
   - **Hesabın silinməsi:** `https://seymur048ibrahimov-wq.github.io/yousurucu/delete-account.html`. Tətbiqin içində də var: Profil → Hesabı sil.
   - **Data safety:**
     - toplanan məlumatlar: dəqiq yer (yalnız tətbiq açıq olanda), ad, telefon, e-poçt, foto (sənədlər), maliyyə məlumatı (yalnız kartın maskası; ödənişi Epoint emal edir)
     - şifrələnir: Bəli
     - silinmə istənilə bilər: Bəli
   - **Location permission:** yalnız ön planda istifadə olunur ("Foreground only").
   - Hədəf auditoriya: 18 yaşdan yuxarı. Kateqoriya: **Maps & Navigation** və ya **Travel & Local**.

## 3. App Store (iOS)
- PWABuilder → **iOS** paketi Xcode layihəsi verir. Onu yığmaq üçün **Mac lazımdır**. Mac yoxdursa, **Codemagic** bulud xidmətindən istifadə edin (pulsuz limit var, Apple developer hesabı ilə qoşulur).
- Apple Developer hesabı GO ROUTE MMC adına açılır (D-U-N-S nömrəsi ilə). İllik haqqı 99 $-dır.
- Apple-ın vacib tələbləri:
  - **Google ilə giriş varsa, "Sign in with Apple" da olmalıdır** (qayda 4.8). "Apple ilə davam et" düyməsi hər iki tətbiqə əlavə olunub və iPhone, iPad və Mac-da görünür. Onu işə salmaq üçün Firebase Console → Authentication → Sign-in method → **Apple** provayderini aktiv edin. Bunun üçün Apple Developer-də Services ID və Key yaratmaq lazımdır; Firebase səhifəsi hər addımı göstərir.
  - **Hesabın tətbiqin içində silinməsi** (qayda 5.1.1(v)) — hazırdır.
  - Yer icazəsinin izahı: "Sifarişləri yaxınlıqdakı müştərilərə göstərmək və naviqasiya üçün".
  - Sürücü tətbiqləri ümumi App Store-a, ya da **Unlisted distribution** ilə yerləşdirilə bilər. Unlisted variantı yalnız link ilə açılır və sürücü tətbiqləri üçün daha rahatdır.

## 4. Yeniləmələr
Kod GitHub Pages-dən yükləndiyi üçün `index.html` faylını yeniləmək kifayətdir: tətbiq mağazaya yenidən yüklənmədən yenilənir. Hər dəfə `sw.js`-dəki `CACHE` versiyasını artırın.
