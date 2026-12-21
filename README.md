## Merhaba, ben Yusuf

Yapay zekâyı soru sorulan bir araç olarak değil, sistemlere bağlanıp gerçek iş yapan bir çalışma arkadaşı olarak kullanıyorum.
Lisede web tasarımı ve programlama okudum; bugün projelerimi **Claude** ile, ne yapılacağına ve sonucun doğru olup olmadığına ben karar vererek geliştiriyorum.

### Projeler

#### [Vaziyet](https://github.com/yusufeerdem/vaziyet): konut projeleri için canlı satış paneli

Hayali bir PropTech şirketi: kurumsal site, Satış Paneli ve kendi **MCP sunucusu**.
Danışman panelde bir villayı "Satıldı" yaptığında müşteri sitesi sayfa yenilenmeden güncellenir.
Claude'a Vaziyet'i bağlayıp Türkçe sorulabilir: "Satışta kaç villa kaldı?", "V06'yı rezerve et."

[Siteyi açın](https://yusufeerdem.github.io/vaziyet/) · [Satış Paneli](https://yusufeerdem.github.io/vaziyet/panel/)

#### [Gökçekoy Villaları](https://github.com/yusufeerdem/Gokcekoy-Villa-Web-Sitesi): Vaziyet'in ilk müşterisi

Ege kıyısında hayali bir villa projesinin altı sayfalık sitesi: kaydırdıkça gündüzden geceye ilerleyen drone çekimi,
tanıtım filmi ve koyun kuşbakışı fotoğrafı üzerinde canlı satış planı.

[Siteyi açın](https://yusufeerdem.github.io/Gokcekoy-Villa-Web-Sitesi/)

<p>
  <img src="https://raw.githubusercontent.com/yusufeerdem/vaziyet/main/docs/panel.jpg" alt="Vaziyet Satış Paneli" width="49%">
  <img src="https://raw.githubusercontent.com/yusufeerdem/Gokcekoy-Villa-Web-Sitesi/main/docs/ana-sayfa.jpg" alt="Gökçekoy Villaları ana sayfası" width="49%">
</p>

### Nasıl çalışıyorum

- **MCP ile bağlantı:** Claude'u veritabanına (Supabase), görsel ve video üretimine (Higgsfield) ve GitHub'a bağlıyorum. Vaziyet için kendi MCP sunucumu yazdım.
- **Kurallar dosyası ve skill'ler:** Her projenin kuralları `CLAUDE.md` dosyasında, marka bilgileri skill dosyalarında. Claude her seferinde baştan anlatılmadan aynı kurallarla çalışır.
- **Denetçi ajanlar:** Yayından önce ayrı bir ajan siteyi telefon ve bilgisayar boyutunda, erişilebilirlik ve güvenlik açısından denetler; bulunan hatalar düzeltilmeden yayına çıkılmaz.
- **Güvenlik:** Yetki kuralları veritabanının kendisinde; gizli anahtarlar koda yazılmaz.

Araçlar: HTML · CSS · JavaScript · Supabase (Postgres, gerçek zamanlı yayın, Edge Functions) · GitHub Pages · Claude · Higgsfield

<sub>Projelerdeki şirketler, villalar, fiyatlar ve kişiler hayalidir; portföy çalışması olarak hazırlanmıştır.</sub>
