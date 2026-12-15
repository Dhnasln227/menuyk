# DUKA — Supabase ortak ekip kurulumu

Bu sürüm mevcut GitHub Pages arayüzünü korur; rota, gidildi bilgileri, ziyaret tarihleri, saha notları ve cihazdan yüklenen KMZ/KML katmanlarının ayrıştırılmış nokta kayıtlarını tek bir Supabase satırında ortak olarak saklar. Değişiklikler Supabase Realtime ile diğer açık cihazlara aktarılır. Tarayıcıdaki localStorage yalnızca çevrimdışı/yerel önbellek olarak tutulur.

## 1. Supabase projesi oluşturun

1. https://supabase.com adresinde oturum açın ve yeni bir proje oluşturun.
2. Proje açılınca **Project Settings → API** bölümüne girin.
3. **Project URL** ve **anon / publishable public key** değerlerini alın. `service_role` veya `secret` anahtarını kesinlikle kullanmayın.

## 2. Veritabanı tablosunu kurun

1. Supabase projesinde **SQL Editor → New query** bölümünü açın.
2. Bu ZIP içindeki `supabase-setup.sql` dosyasının tamamını çalıştırın.

## 3. Tek ortak kullanıcı oluşturun

1. **Authentication → Users → Add user** bölümüne gidin.
2. E-posta olarak `ekip@duka.com` girin.
3. Ekibin kullanacağı ortak şifreyi belirleyin ve kullanıcıyı oluşturun. Kullanıcıyı doğrulanmış (confirmed) olarak oluşturun.
4. **Authentication → Providers → Email** bölümünde yeni kullanıcı kayıtlarını (sign-ups) kapatın. Böylece ziyaretçiler kendi hesaplarını açamaz; yalnızca sizin oluşturduğunuz ortak hesapla giriş yapılır.

> Şifreyi HTML dosyasına yazmayın. Şifre Supabase Auth tarafından doğrulanır.

## 4. Siteyi Supabase'e bağlayın

`index.html` dosyasını açın ve en üstteki Supabase ayarlarını bulun:

```js
const SUPABASE_URL = 'https://whklrphamskniykfgzdf.supabase.co';
const SUPABASE_ANON_KEY = 'sb_publishable_2wy3k3N6x3ZxoUEETdy67w_0YB1NjkG';
```

İlk satıra Project URL, ikinci satıra anon / publishable public key değerini girin. `service_role` / `secret` anahtarını buraya koymayın.

## 5. GitHub Pages'e yayınlayın

Güncellenen `index.html`, `supabase-setup.sql`, `README-SUPABASE.md` ve mevcut görsel/KMZ dosyalarını GitHub deposuna yükleyin. GitHub Pages aynı şekilde siteyi yayınlamaya devam eder.

## 6. İlk veri aktarımı

İlk açılışta, mevcut yerel saha kayıtlarının en güncel olduğu cihazdan ortak hesaba giriş yapın. Supabase tablosu boşsa bu cihazdaki mevcut rota, gidildi işaretleri, tarihler, notlar ve yüklenmiş KMZ katmanlarının nokta kayıtları ilk ortak kayıt olarak buluta aktarılır. Sonraki cihazlar buluttaki ortak veriyi indirir.

## Önemli notlar

- Tüm ekip üyeleri aynı `ekip@duka.com` hesabı ve ortak şifreyle giriş yapar.
- Bir cihazdaki rota, ziyaret, not veya KMZ katmanı değişikliği diğer açık cihazlara gönderilir.
- İlk açılışta mevcut verisi en güncel cihazı kullanın. Bulutta kayıt oluştuktan sonra bulut verisi esas alınır.
- Bu ortak hesap yaklaşımı kullanıcı bazlı işlem geçmişi tutmaz; herkes aynı yetkiye sahiptir.
- Supabase proje URL'si ve public anon/publishable key istemci tarafında bulunabilir; güvenlik RLS politikaları ve Auth oturumu ile sağlanır. `service_role` anahtarı asla tarayıcıya veya GitHub'a koyulmamalıdır.
- Bu sürüm özel yüklenen KMZ/KML dosyalarının ayrıştırılmış saha kayıtlarını ortak veritabanında tutar; orijinal dosyanın ikili kopyasını Storage'a yüklemez.
