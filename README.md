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
