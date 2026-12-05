# Mesai Takip

Vardiyalı çalışma için mesai giriş/çıkış, fazla mesai ve resmî tatil ek ücreti takibi. Tek dosya (`index.html`), telefona göre tasarlandı. Giriş: Firebase Authentication, veri: Firestore.

## Kurulum
1. Firebase Console'da proje aç → Authentication (E-posta/Şifre) etkinleştir, kullanıcıyı elle ekle.
2. Firestore'u oluştur, `firestore.rules` içeriğini Rules sekmesine yapıştır.
3. Authentication → Settings → Authorized domains'e `ismailkrk-lab.github.io` ekle.
4. Proje ayarlarındaki web yapılandırmasını `index.html` içindeki `firebaseConfig` alanına yaz.
5. Repo → Settings → Pages → Deploy from a branch → `main` / root.

## Kurallar (Ayarlar'dan değiştirilebilir)
- Döngü: 2 gündüz (06:30–18:30), 2 gece (18:30–06:30), 2 izin.
- Erken giriş vardiya başından sayılır; gerekli çıkış = sayılan giriş + 12 sa; eksik dakika TL olarak düşer.
- Kart sınırları dışındaki gün çalışılmamış sayılır.
- Saatlik ücret = maaş / 225; 195 sa üstü ×1,5; resmî tatil saatleri için +1 saatlik ücret; yıllık, idari ve sosyal izin günü 7,5 sa (idari ve sosyal: 1 Temmuz 2026 sonrası).

## Hesap kuralları (Eylül, Ekim, Kasım 2026 bordrolarıyla doğrulandı)
- Saatlik ücret = net maaş / 225. Vardiya 11 sa, izin günü 7,5 sa (izinde off günler de sayılır).
- Fazla mesai tabanı = 7,5 × (30 − ayın Pazar sayısı). Fazla mesai = (toplam saat − taban) × 1,5 × saatlik ücret.
- Ay sonu yatan = maaş + dil tazminatı + fazla mesai + "diğer net kalemler" (TSS kesintisi ve sabit düzeltme; bordroda 988,35 kesinti; Ayarlar'da eksi koymadan yazılır).
- Devam primi (bordrodaki görev standardı uyum primi) ayrı, ertesi ayın 15'inde yatar.
- Erken çıkış süresi (gerekli çıkış = sayılan giriş + 12 sa) toplam saatten düşer, yani fazla mesaiden ×1,5 ile kesilir. Eylül 2026'da 4,5 sa erken çıkış bordroda böyle görüldü.
- Bordro ile hesap arasında açıklanamayan saat farkı olursa güne "Saat düzeltmesi" girilir (Eylül 2026: −4,5 sa).
