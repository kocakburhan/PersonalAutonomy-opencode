# PersonalAutonomy Marketing Agent Kullanim Rehberi

Bu rehber Marketing Agent'i kullanacak marketer'lar icindir. Teknik detaylari bilmeniz gerekmez;
dogru klasoru acmaniz ve agent'a ne istediginizi net soylemeniz yeterlidir.

## Kisa Ozet

PersonalAutonomy Marketing Agent, opencode icinde calisan bir pazarlama calisma arkadasidir.
Fikirleri gercekci sekilde degerlendirir, pazar ve rakip arastirmasi yapar, PRD ve coder brief
hazirlar, kampanya ve satis materyali uretir, haftalik plan cikarir ve ciktıları proje
klasorunuzde dogru yere dosyalar.

## Klasor Mantigi

Ana model artik basittir:

```text
Projects/
  AGENTS.md
  onboarding-guide.md
  .pa/
    marketer-profile.md
    onboarding-install.json
    onboarding/
      scripts/
  x-projesi/
  y-projesi/
```

`Projects/` ana klasoru yalnizca:

- ilk onboarding
- opencode global skill kurulumu
- kullanici/marketer profilini toplama
- yeni proje klasoru olusturma

icin kullanilir.

Gercek calisma her zaman proje klasorunde yapilir:

```text
Projects/x-projesi/
```

Her proje ayri opencode workspace ve ayri opencode session olarak acilir. Bir projenin dosyalari baska
bir projenin dosyalariyla karistirilmaz.

## opencode Global Skill Kurulumu

Marketer'lar opencode'u kullanmaya baslamadan once su global skill'leri kendi bilgisayarlarina
kurmalidir:

1. **superpowers** → https://github.com/obra/superpowers
2. **docx** → https://github.com/anthropics/skills/tree/main/skills/docx
3. **pdf** → https://github.com/anthropics/skills/tree/main/skills/pdf
4. **pptx** → https://github.com/anthropics/skills/tree/main/skills/pptx
5. **xlsx** → https://github.com/anthropics/skills/tree/main/skills/xlsx

Daha iyi fikir gelistirme, kampanya yonu secme, teklif veya ozellik sekillendirme ve belirsiz
strateji konusmalari icin `brainstorming` skill'inin (superpowers ile gelir) kurulu ve aktif olmasi onerilir.

## Ilk Kullanim

1. opencode'da ana `Projects/` klasorunu acin.
2. Resmi Projects root installer `AGENTS.md` ve `onboarding-guide.md` dosyalarini kursun.
3. Onboarding agent sizi tanisin ve `.pa/marketer-profile.md` profilini olustursun.
4. Global skill checklist'ini tamamlayin.
5. Yeni proje icin opencode'a soyleyin:

```text
x isminde proje olustur.
```

opencode isletim sisteminize uygun onayli scripti calistirir ve `Projects/x` klasorunu olusturur.
Windows'ta `.ps1`, macOS'ta `.sh` scriptleri kullanilir. Sonra size sunu soyler:

```text
Projeye devam etmek icin opencode'da Projects/x klasorunu ac ve yeni bir opencode oturumu baslat.
```

## Proje Klasorunde Calisma

Proje klasorunu actiginizda sunlardan birini isteyebilirsiniz:

- Fikrim var, once gercekci sekilde degerlendir.
- Fikrim yok, veri ve rakip bosluklarindan firsat bul.
- Proje baglamini tamamlayalim.
- PRD hazirla.
- Coder brief hazirla.
- Pazar/rakip/musteri arastirmasi yap.
- Landing page, e-posta, sosyal medya veya reklam metni uret.
- B2B satis, outbound, demo veya teklif plani hazirla.
- Haftalik calisma planini hazirla.
- Yatirimci dokumanlari veya data room hazirligi yap.

## Fikir Degerlendirme

Fikir degerlendirme ayri klasor degildir. Proje klasorunun icinde yapilir. Agent fikri
desteklemek zorunda degildir; pazar, rakip, musteri, maliyet, dagitim, sizin avantajiniz ve
uygulanabilirlik acisindan acimasizca tartar.

Fikir degerlendirme dosyalari genelde buralara yazilir:

- `02-arastirma/fikir-degerlendirme/`
- `03-strateji/dogrulama/`
- `KARARLAR.md`
- `DURUM.md`

Fikir `Denenmeye Degmez` cikarsa proje klasoru silinmez. Gerekce kaydedilir; revizyon, pivot,
arsivleme veya baska proje yonu secilebilir.

## En Onemli Klasorler

```text
00-gelen-kutusu/        Sizden gelen ham fikir, not, link ve yuklemeler
01-baglam/              Urun, hedef kitle, marka, kisit ve rakip baglami
02-arastirma/           Pazar, rakip, musteri, trend ve fikir degerlendirme
03-strateji/            Dogrulama, konumlandirma, fiyat, pazara giris, buyume
04-urun/                MVP, PRD, coder brief, urun kararlari
05-haftalik-planlar/    Haftalik ve gunluk is plani
06-pazarlama-uygulamalari/ Dijital, saha ve hibrit uygulama dosyalari
08-raporlar/            Haftalik, pazarlama, analitik, yatirimci ve finansal raporlar
10-final/               Sadece sizin onayladiginiz final teslimler
11-notlar/              Notlar ve bilgi-haritasi
```

## Gorev Kapanisi

Bir gorevin tamamlandigi uretilen dosya veya guncellenen dokumanla acikca kanitlaniyorsa agent
gorevi kapatabilir ve size bilgi verir. Harici aksiyonlar, ornegin gorusme yapmak, teklif
gondermek veya saha ziyareti tamamlamak, siz tamamladiginizi soyleyene kadar acik kalir. Final
yayin veya teslim her zaman acik onay ister.

## Iyi Baslangic Promptlari

Yeni proje klasorunde:

```text
Bu proje workspace'ini incele. PROJE.md, DURUM.md, KARARLAR.md ve 01-baglam klasorunu oku.
Once fikri mi degerlendirecegiz, proje baglamini mi tamamlayacagiz, yoksa direkt bir cikti mi
uretecegiz bana sor.
```

Fikir degerlendirme:

```text
Bu fikri denemeye deger mi diye degerlendir. Beni memnun etmeye calisma; gercekci, kanitli ve
pragmatik ol. Eksik bilgileri sor, arastirma yap, riskleri yaz ve onerini 03-strateji/dogrulama
altinda topla.
```

Haftalik plan:

```text
Bu hafta icin gercekci bir pazarlama calisma plani hazirlayalim. Mevcut DURUM.md, PROJE.md ve
gecen haftanin planini oku. Sonra bana bu hafta icin en onemli hedefleri sor.
```

Finale alma:

```text
Bu ciktiyi onayliyorum. Kaynak dosyayi koru, final kopyasini 10-final altinda dogru klasore al
ve DURUM.md dosyasinda bu teslimi belirt.
```

## Sifirdan Kurulum: Projects Klasorunu Actiktan Sonra

Bu bolum, kullanicinin kendi bilgisayarinda PersonalAutonomy Marketing Agent'i ilk kez kurarken
izleyecegi pratik akistir.

### 1. Ana Projects klasorunu hazirlayin

Bilgisayarinizda veya Google Drive ile senkronize edilen alanda bir ana klasor olusturun:

```text
Projects/
```

Bu klasor sizin ana kontrol merkezinizdir. Gercek proje dosyalari daha sonra bu klasorun altinda
olusturulur:

```text
Projects/x-projesi/
```

Ana `Projects/` klasorunde PRD, kampanya, rapor veya proje ciktisi uretilmez. Burada yalnizca
kurulum, onboarding, profil toplama ve yeni proje olusturma yapilir.

### 2. opencode'da Projects klasorunu acin

opencode'u acin ve workspace/root olarak ana `Projects/` klasorunu secin.

Dogru:

```text
Projects/
```

Yanlis:

```text
Belgeler/
Masaustu/
Projects/x-projesi/
```

Ilk kurulumda proje klasorunu degil, ana `Projects/` klasorunu acmalisiniz. Proje klasorune daha
sonra gececeksiniz.

### 3. GitHub repo linkini kopyalayin

Size verilen resmi PersonalAutonomy Marketing Agent GitHub reposunu tarayicida acin.

GitHub'da:

1. Repo sayfasinda yesil `Code` butonuna tiklayin.
2. `HTTPS` sekmesini secin.
3. Linki kopyalayin.

Link su formata benzer:

```text
https://github.com/<OWNER>/<REPO>.git
```

Bu rehberde bu linki `<GITHUB_REPO_URL>` olarak gosteriyoruz.

### 4. opencode'a kurulum promptunu verin

Ana `Projects/` klasoru opencode'da acikken opencode'a su promptu verin. `<GITHUB_REPO_URL>` yerine
GitHub'dan kopyaladiginiz linki yapistirin:

```text
https://github.com/kocakburhan/PersonalAutonomy-opencode

Şu anda Google Drive ile senkronize ana "Projects" klasöründeyiz.
Ben bu repodaki PersonalAutonomy Marketing Agent'ı kullanacak marketer'ım.

Kurulumu serbest elle yapma. Repoyu geçici bir klasöre klonla veya indir.
İşletim sistemime göre resmi Projects root installer'ını çalıştır:
- Windows: scripts/install-projects-root.ps1
- macOS: scripts/install-projects-root.sh

Installer'ı repo URL'si olarak https://github.com/kocakburhan/PersonalAutonomy-opencode ve sürüm olarak latest
ile çalıştır. Hedef kök şu anda opencode'da açık olan ana Projects klasörüdür.

Kurulumdan sonra şunları doğrula:
1. Projects/AGENTS.md oluşturuldu ve PersonalAutonomy Projects bootstrap'ı içeriyor.
2. Projects/onboarding-guide.md oluşturuldu.
3. Projects/.pa/onboarding-install.json içinde repo_url ve installed_version doğru.
4. Projects/.pa/onboarding/scripts/ altında check/update installer scriptleri mevcut.

Sonra bana opencode için manuel kurmam gereken global skill'leri listele. Skill'leri benim manuel
kuracağımı varsay; kurulu olmayan skill'i varmış gibi kullanma.

Plugin listesinden sonra onboarding akışını başlat:
1. Benden reusable marketer profilimi topla.
2. Profili Projects/.pa/marketer-profile.md dosyasına UTF-8 olarak yaz.
3. Türkçe konuşmalarda ve Türkçe dosyalarda Türkçe karakterleri doğru kullan; "satış için çok
   mantıklı" yaz, "satis icin cok mantikli" yazma.
4. Yeni proje istediğimde resmi create-project akışını kullan:
   Windows'ta scripts/create-project.ps1, macOS'ta scripts/create-project.sh.
5. Proje oluşturulduktan sonra bana Projects/<proje-adı> klasörünü opencode'da yeni workspace ve yeni
   task olarak açmam gerektiğini söyle.
```

### 5. Plugin checklist'ini tamamlayin

opencode onboarding sirasinda sizden global skill'leri kontrol etmenizi ister. Kurulacak
global skill'ler:

1. **superpowers** → https://github.com/obra/superpowers
2. **docx** → https://github.com/anthropics/skills/tree/main/skills/docx
3. **pdf** → https://github.com/anthropics/skills/tree/main/skills/pdf
4. **pptx** → https://github.com/anthropics/skills/tree/main/skills/pptx
5. **xlsx** → https://github.com/anthropics/skills/tree/main/skills/xlsx

Bu skill'leri opencode global skill olarak kurun. Skill kurulumu tamamlanmadan da bazi isler
yapilabilir, ama sistemden tam verim almak icin bu listeyi tamamlamak daha dogrudur.

Belirsiz fikir, kampanya yonu, teklif veya strateji konusmalari icin `brainstorming` skill'i de
(superpowers ile gelir) aktifse kullanilabilir.

### 6. Marketer profilinizi doldurun

opencode size kisa bir profil formu sorar. Bu profil her yeni projede tekrar tekrar ayni bilgileri
anlatmamaniz icin kullanilir.

Tipik olarak sunlari sorar:

- yasadiginiz sehir/ulke veya calisma lokasyonunuz
- mesleginiz veya ana isiniz
- uzmanlik alanlariniz
- marketing, satis, is gelistirme, icerik, topluluk veya saha tecrubeniz
- mevcut network, kitle, musteri erisimi veya kanallariniz
- haftalik zaman ve yaklasik butce araliginiz

Bilmediginiz veya paylasmak istemediginiz alanlara `belirtmek istemiyorum` yazabilirsiniz.

Profil kaydedildikten sonra ana `Projects/` klasorunde su dosya olusur:

```text
Projects/.pa/marketer-profile.md
```

### 7. Ilk projenizi olusturun

Profil tamamlandiktan sonra opencode'a yeni proje olusturmasini soyleyin:

```text
x-projesi isminde yeni proje olustur.
```

Ya da daha acik yazmak isterseniz:

```text
Bu Projects klasorunun altinda x-projesi isminde yeni bir PersonalAutonomy proje workspace'i
olustur. Windows'ta resmi create-project.ps1 akisini, macOS'ta create-project.sh akisini kullan.
GitHub repo kaynagi olarak daha once verdigim repo URL'sini ve v5.5.2 surumunu kullan. Proje
olusunca bana hangi klasoru opencode'da acmam gerektigini soyle.
```

opencode bu adimda scripti calistirir. Script sunlari yapar:

- `Projects/x-projesi/` klasorunu olusturur.
- `PROJE.md`, `DURUM.md`, `KARARLAR.md` dosyalarini olusturur.
- proje klasor yapisini kurar.
- ana profili projeye kopyalar.
- `.pa/agent/` altina Marketing Agent paketini kurar.
- release manifest hashlerini dogrular.
- baslangic haftalik plan iskeletini olusturur.

### 8. Proje klasorunu yeni opencode workspace olarak acin

Proje olustuktan sonra ana `Projects/` klasorunde calismaya devam etmeyin.

opencode'un soylemesi gereken yonlendirme sudur:

```text
Projeye devam etmek icin opencode'da Projects/x-projesi klasorunu ac ve yeni bir opencode oturumu baslat.
```

Siz de opencode'da yeni workspace/root olarak su klasoru acin:

```text
Projects/x-projesi/
```

Bu proje icin yeni bir opencode session baslatin. Bundan sonra fikir degerlendirme, arastirma, PRD,
kampanya, satis, haftalik plan ve diger tum isler bu klasorde yapilir.

### 9. Proje klasorunde ilk mesaji verin

Yeni proje klasorunu actiktan sonra opencode'a sunu yazabilirsiniz:

```text
Bu proje workspace'ini incele. PROJE.md, DURUM.md, KARARLAR.md ve 01-baglam klasorunu oku.
Once fikri mi degerlendirecegiz, proje baglamini mi tamamlayacagiz, yoksa direkt bir cikti mi
uretecegiz bana sor.
```

Eger hazir fikriniz varsa:

```text
Bu fikri denemeye deger mi diye degerlendir. Beni memnun etmeye calisma; gercekci, kanitli ve
pragmatik ol. Eksik bilgileri sor, arastirma yap, riskleri yaz ve onerini proje icinde
03-strateji/dogrulama altinda topla.
```

Eger henuz fikriniz yoksa:

```text
Henuz net fikrim yok. Benim profilime, sehir/network avantajima, zamanima ve butceme gore veri,
sikayet, trend ve rakip bosluklarindan denenebilir fikirler bul.
```

### 10. Sonraki projelerde ayni kurulumu tekrar yapmayin

Ana `Projects/` klasorunde profiliniz zaten varsa, yeni proje icin bastan kendinizi anlatmaniz
gerekmez. Sadece ana `Projects/` klasorunu opencode'da acip sunu soyleyin:

```text
y-projesi isminde yeni proje olustur.
```

opencode mevcut `Projects/.pa/marketer-profile.md` dosyasini yeni projeye kopyalar ve proje
klasorunu hazirlar.

### 11. Sorun olursa ne yapmali?

Kurulum veya proje olusturma sirasinda hata olursa ayni komutu tekrar tekrar denemeyin. opencode'dan
kisa hata ozeti isteyin:

```text
Bu kurulum hatasini kisa ve teknik olmayan sekilde ozetle. Hangi adimda kaldik, hangi dosya veya
izin eksik, Burhan Kocak'a ne iletmem gerekiyor yaz.
```

Ozellikle su durumlar hata sebebi olabilir:

- GitHub repo linki yanlis kopyalanmistir.
- Git bilgisayarda kurulu degildir veya PATH uzerinde degildir.
- Google Drive klasoru henuz senkronize olmamistir.
- Hedef proje klasoru bos degildir.
- opencode yanlis klasorde acilmistir.
- Manifest dogrulamasi basarisiz olmustur.
