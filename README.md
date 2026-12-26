# Keyif Katalog

TMDB verileriyle çalışan, tek dosyalık bir film ve dizi katalog sitesi. Video oynatmaz; film ve dizilerin bilgilerini, afişlerini, fragmanlarını ve Türkiye'de abonelikle izlenebileceği platformları gösterir.

## Kurulum

1. https://www.themoviedb.org hesabı açın ve https://www.themoviedb.org/settings/api adresinden ücretsiz API anahtarı alın.
2. `index.html` dosyasını tarayıcıda açın. İlk açılışta API anahtarınızı girin. Anahtar yalnızca tarayıcınızın localStorage alanında saklanır.

## GitHub Pages ile yayınlama

1. GitHub'da yeni bir public repo oluşturun (ör. `keyif-katalog`).
2. Bu klasördeki dosyaları repoya yükleyin.
3. Repo ayarlarında **Settings → Pages** bölümüne gidin.
4. **Source** olarak `Deploy from a branch`, branch olarak `main` ve klasör olarak `/ (root)` seçin.
5. Birkaç dakika içinde siteniz `https://KULLANICIADI.github.io/keyif-katalog/` adresinde yayında olur.

## Önemli notlar

- Bu projede izinsiz film ya da dizi barındırılmaz ve oynatılmaz. Sadece TMDB'nin metadata'sı kullanılır.
- TMDB kullanım koşulları gereği sitede TMDB'nin kaynak olarak belirtilmesi gerekir. Footer'da bu bilgi zaten yer alıyor.
- Siteyi halka açarsanız TMDB API anahtarınız tarayıcıya girildiği için kullanıcılar kendi anahtarını girmelidir; anahtarınızı kod içine gömmeyin.
- Site adını ve logosunu değiştirirken, TMDB veya başka bir platformla bağlantılı izlenim yaratan isimlerden kaçının.
