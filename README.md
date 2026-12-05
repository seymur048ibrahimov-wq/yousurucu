# YouTaxi Sürücü (yousurucu)

YouTaxi sürücüləri üçün tətbiq (PWA → Google Play / App Store). Müştəri tətbiqi, admin paneli, Total Admin və ödəniş serveri **youtaxi** reposundadır.

**Biznes modeli:** müştərinin ödədiyi pul **100% sürücüyə** gedir, komissiya **0%**. Şirkətin gəliri hər sürücüdən **həftəlik 10 ₼ paket haqqıdır**. Yeni sürücü təsdiqlənəndə **7 gün pulsuz** sınaq alır. Bunları admin paneldə **Tariflər və parametrlər** bölməsindən dəyişmək olar.

## Tətbiqdə nə var

- **3 addımlı qeydiyyat:**
  1. Şəxsi məlumat: ad, telefon, doğum tarixi (21+ yaş), FİN, VÖEN, şəhər, dəvət kodu.
  2. Avtomobil: marka, model, il (ən çox 8 yaş), rəng, nömrə nişanı, sinif, oturacaq sayı, avtomobilin kimin adına olduğu.
  3. Sənədlər (şəkillə).
- **Azərbaycanda taksi sürücüsü üçün sənədlər:**
  - profil şəkli (selfi)
  - şəxsiyyət vəsiqəsi (ön və arxa)
  - sürücülük vəsiqəsi
  - texniki pasport
  - **AYNA taksi minik daşımaları icazəsi** (7 il etibarlıdır)
  - AYNA sürücü hazırlığı sertifikatı
  - VÖEN
  - tibbi müayinə və ya narkoloji arayış
  - texniki xidmət müqaviləsi
  - icbari sığorta
  - avtomobilin 4 tərəfdən şəkilləri
  - etibarnamə (avtomobil sürücünün adına deyilsə)
- **Müraciətin vəziyyəti:** gözləmə, rədd edilmə (səbəbi ilə) və bloklanma ekranları. Admin hər sənədi ayrıca təsdiqləyir və ya rədd edir.
- **Həftəlik paket:**
  - Paket aktiv deyilsə, sürücü xəttə çıxa bilmir (Firestore qaydaları da yoxlayır).
  - Ödəniş üsulları: balansdan, kartla, ya da ofisdə nağd (admin qeyd edir).
  - Balansda pul varsa, paket avtomatik yenilənir.
- **Balans:**
  - kart əlavə etmək (Epoint-in təhlükəsiz səhifəsində)
  - balansı kartla artırmaq
  - **pul çıxarmaq** — sorğu göndərilir; admin ya əl ilə köçürür, ya da Epoint avtomatik köçürür
  - əməliyyat tarixçəsi
- **Sifarişlər:** onlayn kartla ödənilən gedişin pulu səfər bitəndə avtomatik sürücünün balansına yazılır. Promo (pulsuz) gedişdə müştərinin ödəmədiyi hissəni şirkət sürücünün balansına yazır.
- Sənədin vaxtı bitəndə sürücü xəttə çıxa bilmir və xəbərdarlıq görür.

## Kolleksiyalar (Firebase layihəsi `bkaugo`)

| Kolleksiya | Məzmun |
|---|---|
| `taxiDriverProfiles/{uid}` | Profil: `status` (draft/pending/approved/rejected/blocked), `approved`, `paidUntilMs` |
| `taxiDriverDocs/{uid}__{növ}` | Sənəd şəkilləri, `status` (pending/approved/rejected), `expiry`, `number` |
| `taxiDrivers/{uid}` | Canlı vəziyyət: xəttdə olub-olmaması, koordinatlar |
| `taxiRides/{id}` | Sifarişlər |
| `taxiWallets/{uid}`, `taxiWalletTx` | Balans və əməliyyatlar (yalnız admin və Functions yazır) |
| `taxiCards` | Kartın maskası və Epoint `card_id` (kart nömrəsi saxlanmır) |
| `taxiWithdrawals` | Pul çıxarma sorğuları |

Qaydalar `firestore.taxi.rules` faylındadır. Mövcud qaydaların içinə yapışdırın: faylda `BAŞLA` və `BİTİR` işarələri arasındakı hissə.

Play Market və App Store addımları **PLAY_STORE.md** faylındadır.
