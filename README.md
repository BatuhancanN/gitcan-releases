<p align="center">
  <img src="gorseller/logo.png" width="112" alt="gitCAN logosu">
</p>

<h1 align="center">gitCAN</h1>

<p align="center">
  Git'i görerek kullan. Windows, Mac ve Linux için Türkçe masaüstü git programı.
</p>

<p align="center">
  <a href="https://github.com/BatuhancanN/gitcan-releases/releases/latest"><b>Son sürümü indir</b></a>
  &nbsp;·&nbsp; <a href="#özellikler">Özellikler</a>
  &nbsp;·&nbsp; <a href="#kurulum">Kurulum</a>
  &nbsp;·&nbsp; <a href="#gizlilik">Gizlilik</a>
</p>

![gitCAN'ın açılışı](gorseller/animasyon-acilis.gif)

gitCAN, projenin geçmişini renkli bir grafik olarak gösterir. Branch'ler, commit'ler, stash'ler ve bekleyen değişiklikler aynı pencerededir; commit, merge ve conflict çözme için komut yazman gerekmez.

![Ana ekran](gorseller/01-ana-ekran.png)

## İndir

| Sistem | İndirilecek dosya |
| --- | --- |
| Windows (64 bit) | `windows-x64-setup.exe` |
| Mac, Apple Silicon (M serisi) | `mac-apple-silicon.dmg` |
| Mac, Intel | `mac-intel.dmg` |
| Linux, Debian ve Ubuntu | `linux-x64.deb` |
| Linux, diğerleri | `linux-x64.AppImage` |

Hepsi [son sürüm sayfasında](https://github.com/BatuhancanN/gitcan-releases/releases/latest). Asıl hedef Windows'tur. **Mac ve Linux paketleri deneyseldir**, Mac paketi her sürümde çıkmayabilir; yoksa [önceki sürümlere](https://github.com/BatuhancanN/gitcan-releases/releases) bak.

## Özellikler

### Geçmişi grafikte gez

Her branch kendi rengiyle akar. Bir commit'e tıklayınca ne değiştiği, bir branch'e tıklayınca nereden açıldığı, en son ne zaman güncellendiği ve ana branch'in ne kadar gerisinde kaldığı sağda yazar. O branch'e ait olmayan commit'ler soluklaşır.

![Grafikte gezinme](gorseller/animasyon-gezinti.gif)

- Bilgisayarındaki (Local) ve sunucudaki (Remote) branch'ler ayrı kartlardadır, klasörlü adlar ağaç gibi açılır.
- Merge commit'inde hangi branch'in kaç commit getirdiği yazar.
- Commit'leri başlıkla arayabilir, iki commit'i seçip farkını görebilirsin.

![Branch özeti](gorseller/05-branch-ozeti.png)

### Değişikliğini gör, seç, commit et

Dosyaya tıkla, farkı oku, commit'e girecekleri seç. Dosyanın tamamını, tek bir bloğu veya yalnızca seçtiğin satırları stage edebilirsin.

![Commit etme](gorseller/animasyon-commit.gif)

Farklar yan yana veya tek sütun gösterilir, satır içinde değişen kelimeler ayrıca işaretlenir.

![Yan yana fark](gorseller/03-diff-yan-yana.png)

### Sürükle, bırak, merge et

Bir branch'i ötekinin üzerine bırak, merge veya rebase seç. Başlamadan önce ne olacağı düz cümleyle yazar: kaç commit gelecek, geçmiş nasıl görünecek.

![Sürükleyip bırakarak merge](gorseller/animasyon-merge.gif)

### Conflict'i aynı pencerede çöz

İki taraf üstte yan yana, sonuç altta durur. Bir tarafı veya ikisini al, istersen sonucu elle yaz. Vazgeçersen işlemi iptal edip başa dönersin.

![Conflict çözme](gorseller/animasyon-conflict.gif)

![Conflict ekranı](gorseller/17-conflict.png)

### Yanlış yaptıysan geri al

Commit, merge ve branch değiştirme gibi işlemler tek düğmeyle geri alınır ve yinelenir. Attığın değişiklikler de önce yedeklenir, hemen ardından geri getirebilirsin. Sunucuya gönderilmiş işlemler geri alınmaz.

![Geri al ve yinele](gorseller/animasyon-geri-al.gif)

### Stash'i kaybetme

Yarım işini adını yazıp kenara koy. Stash'ler hem sol panelde hem grafikte, alındıkları commit'in yanında görünür. Bütün değişiklikleri, yalnızca stage edilenleri veya seçtiğin dosyaları stash'leyebilirsin.

![Stash](gorseller/13-stash.png)

### Commit'leri düzenle

Göndermeden önce geçmişini toparla: sırayı değiştir, commit'leri birleştir, sil veya mesajını düzelt. Onaylayana kadar hiçbir şey değişmez. *(Lisanslı)*

![Commit düzenleme](gorseller/06-commit-duzenle.png)

### Satırın hikâyesini bul

Dosya geçmişi, dosyanın her sürümünü ve o sürümde ne değiştiğini gösterir. Blame ise her satırı kimin, hangi commit'le yazdığını yanına koyar.

| Dosya geçmişi | Blame |
| --- | --- |
| ![Dosya geçmişi](gorseller/08-dosya-gecmisi.png) | ![Blame](gorseller/07-blame.png) |

### GitLab ve GitHub yanında

Merge request'leri ve pull request'leri, onayları, yorumları ve pipeline'ları tarayıcıya geçmeden gör. Yetkin varsa yeni istek aç. Bozulan işin günlüğü program içinde açılır. *(Lisanslı)*

![Merge request](gorseller/10-merge-request.png)

| Pipeline | İş günlüğü |
| --- | --- |
| ![Pipeline](gorseller/11-pipeline.png) | ![İş günlüğü](gorseller/12-is-gunlugu.png) |

### Projeler sekmelerde, tema sana kalmış

Projelerini tarayıcıdaki gibi sekmelerde açık tut. Koyu ve açık tema arasında sağ üstten geç.

| Açık tema | Yeni sekme |
| --- | --- |
| ![Açık tema](gorseller/14-acik-tema.png) | ![Yeni sekme](gorseller/15-baslangic.png) |

### Ayrıca

- SSH, HTTPS ve HTTP ile her git sunucusuna bağlanır: GitLab, GitHub ve diğerleri.
- Clone, fetch, pull ve push; ilerlemeyi gösterir ve durdurulabilir.
- Cherry-pick, revert ve reset.
- Tag, worktree, submodule ve Git LFS.
- Force push yalnızca sunucudaki branch senin gördüğün haldeyse yapılır, başkasının yeni commit'i ezilmez.
- Yeni sürümü kendisi bulur ve sana sorarak kurar.

## Klavye kısayolları

| Kısayol | Ne yapar |
| --- | --- |
| `Ctrl+T` | Yeni sekme |
| `Ctrl+Shift+T` | Kapatılan sekmeyi aç |
| `Ctrl+Tab` | Sonraki sekme |
| `Ctrl+W` | Sekmeyi kapat |
| `Ctrl+F` | Commit ara |
| `Ctrl+Enter` | Commit et |
| `Ctrl+Z` / `Ctrl+Y` | Son işlemi geri al / yinele |
| `F7` / `Shift+F7` | Sonraki / önceki değişiklik veya conflict |
| `Alt+↓` / `Alt+↑` | Sonraki / önceki dosya |
| `Ctrl+S` | Çözülen conflict'i kaydet |
| `Esc` | Grafiğe dön |

## Kurulum

Bilgisayarında **Git 2.28 veya üstü** kurulu olmalı ([git-scm.com](https://git-scm.com/downloads)). gitCAN'ı kullanmak için Google hesabıyla giriş yapılır.

**Windows:** Kurulum dosyasını çalıştır. Paket imzalı olmadığı için Windows "Bilgisayarınızı korudu" uyarısı gösterebilir. Dosyayı bu sayfadan indirdiysen *Ek bilgi* ve *Yine de çalıştır* ile devam et.

**Mac:** `.dmg` dosyasını aç, gitCAN'ı Uygulamalar klasörüne sürükle. Paket Apple hesabıyla imzalı olmadığı için ilk açılışta engellenir. *Sistem Ayarları > Gizlilik ve Güvenlik* bölümünden *Yine de Aç* seç.

**Debian ve Ubuntu:** Dosyayı indirdiğin klasörde:

```bash
sudo apt install ./gitCAN-*-linux-x64.deb
```

**Diğer Linux'lar:**

```bash
chmod +x gitCAN-*-linux-x64.AppImage
./gitCAN-*-linux-x64.AppImage
```

## Ücretsiz mi?

Temel git işleri ücretsizdir. Yeni üyeler lisanslı özellikleri de 14 gün dener; deneme bitince program çalışmaya devam eder, yalnızca lisanslı özellikler kapanır.

| Ücretsiz | Lisanslı |
| --- | --- |
| Grafik, branch, commit, diff | GitLab ve GitHub bağlantısı |
| Merge, rebase, cherry-pick, conflict çözme | Commit'leri düzenleme |
| Stash, geri al, dosya geçmişi, blame | Worktree ve submodule ekleme ve kaldırma |
| Clone, fetch, pull, push, tag | Git LFS'e dosya türü ekleme ve çıkarma |

## Gizlilik

**Hesap sunucusuna gidenler:** Google hesabındaki adın, e-posta adresin ve kullanıcı numaran, bilgisayarını ayırt eden bir kod, program sürümü ve kullanım istatistikleri. İstatistikler programı ne kadar kullandığın, hangi işlemi kaç kez yaptığın, çıkan hataların türü, kaç proje açtığın, projelerindeki yazılım dillerinin adları ve oranları, işletim sistemin ve temandır. Hesabınla birlikte tutulur, 1 yıl saklanır.

**Hesap sunucusuna gitmeyenler:** Kodların, repo, branch ve dosya adların, commit mesajların, git sunucularının adresleri ve token'ların.

Metnin tamamı giriş ekranında onaylamadan önce okunur. Hesabını programdan istediğin an silebilirsin. Veriler reklam için kullanılmaz ve satılmaz.

![Giriş ekranı](gorseller/16-giris.png)

## Sorun mu buldun?

[Buradan yaz](https://github.com/BatuhancanN/gitcan-releases/issues). Sürümünü, işletim sistemini ve ne yaparken olduğunu eklemen yeterli. Bu sayfa herkese açıktır; ekran görüntüsünde özel proje adı, adres veya token kalmadığına dikkat et.

---

<p align="center">
  Geliştiren: <b>Batuhan CAN</b> · <a href="https://canbatuhan.com">canbatuhan.com</a><br>
  <sub>Görüntülerdeki proje, kişiler ve adresler örnektir.</sub>
</p>
