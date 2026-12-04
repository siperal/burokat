# Bürokat

Tüm işiniz tek bir kutuda: CRM ve faturalandırma (Dolibarr), dosyalar ve takvimler (Nextcloud), çevrimiçi ofis (Collabora), web sitesi (Joomla) ve Git (Gitea); hepsi tek bir kontrol panelinden yönetilir ve size ait bir sunucuda barındırılır.

Ürün sayfası: [www.burokat.com](https://www.burokat.com)  
ISO dosyalarını indirmek için `releases` bölümüne bakın.

Bu sürüm tam teşekküllü bir işletim sistemidir. ISO dosyasını önyükleyin, iki soruyu yanıtlayın; ardından bilgisayar, tüm uygulamalar çalışır halde açılır. Kurulum sırasında internet bağlantısı gerekmez: her şey ISO dosyasında mevcuttur.

## Kontrol Paneli

### Gösterge Paneli

![Gösterge Paneli](./docs/dashboard.tr.png)

### Uygulamalar

![Uygulamalar](./docs/apps.tr.png)

## İndirmeler

| Dosya                             | Şu amaçlarla kullanın                       |
| --------------------------------- | ------------------------------------------- |
| `burokat-0.1.0-x86_64.iso`        | Yeni kurulumlar: USB belleğe kaydedin veya bir sanal makineye ekleyin |
| `burokat-0.1.0-x86_64.iso.sha256` | İndirme işleminin tamamlandığını ve dosyada herhangi bir değişiklik olmadığını kontrol etme |

Kullanmadan önce indirdiğiniz dosyayı kontrol edin. Her iki dosyayı da aynı klasörde saklayın:

```bash
sha256sum -c burokat-0.1.0-x86_64.iso.sha256
```

Ekrana `OK` yazması gerekir. Windows’ta, PowerShell’de `Get-FileHash burokat-0.1.0-x86_64.iso` komutunu çalıştırın ve sonucu `.sha256` dosyasının içeriğiyle karşılaştırın.

## İhtiyacınız olan şeyler

- 64 bit (x86_64) bir bilgisayar veya sanal makine. Hem UEFI hem de eski BIOS desteklenmektedir.
- Önerilen: 4 CPU çekirdeği, 8 GB RAM ve 64 GB disk alanı. Sistem ve uygulamalar,
  herhangi bir veri eklemeden önce yaklaşık 15 GB yer kaplar.
- Gerçek donanıma kurulum için en az 8 GB'lık bir USB bellek.
- DHCP özellikli kablolu bir ağ (normal bir ofis veya ev yönlendiricisi).

> **Yükleme yapacağınız disk tamamen silinecektir.** İçinde ihtiyacınız olan hiçbir şeyin
> bulunmadığı bir bilgisayar veya disk kullanın.

## Yükleme

1. **ISO dosyasını bir USB belleğe yazın**; bunun için [Fedora Media Writer](https://fedoraproject.org/workstation/download),
   [balenaEtcher](https://etcher.balena.io/) veya `dd` komutunu kullanabilirsiniz. Dosyayı
   belleğe kopyalamak işe yaramaz. Sanal makine için ISO dosyasını CD/DVD olarak ekleyin.
2. **Bundan önyükleme yapın.** Çoğu bilgisayarda F12, F11 veya Esc gibi bir tuş,
   bilgisayar açıldığında önyükleme menüsünü açar.
3. **Diski seçin.** Bir metin ekranında kullanılabilecek diskler listelenir (
   USB bellek listede yer almaz). Diskin numarasını girin, ardından onaylamak için `ERASE` yazın.
4. **Yönetici şifresini seçin.** Şifre en az 10 karakterden oluşmalıdır: harfler,
   rakamlar ve `!#$%&()*+,-./:;<=>?@^_{|}~`. Boşluklar, tırnak işaretleri ve ters eğik çizgiler
   kullanılamaz. Bu ekrandaki klavye düzeni ABD İngilizcesidir. Bu
   şifreyi güvenli bir yerde saklayın. Bu şifre, kontrol paneline ve makineye
   `admin` olarak giriş yapmanızı sağlar.

Geri kalanı kendi kendine ilerler ve birkaç dakika sürer. Ardından bilgisayar
Bürokat ile yeniden başlar. Bu gerçekleştiğinde USB belleği çıkarın.

İlk başlatmada Bürokat kendini kurar ve uygulamaları yükler; bu işlem
birkaç dakika daha sürer. Hazır olduğunda ekranda
kontrol panelinin adresi görüntülenir.

## İlk adımlar

1. **Adların ağınızda çalışmasını sağlayın.** Her uygulamanın `burokat.lan` altında
   kendine ait bir adresi vardır (örneğin `cloud.burokat.lan`). Ya
   yönlendiricinizin DHCP “DNS sunucusu” ayarını Bürokat makinesine yönlendirin ve Bürokat'ın
   yerleşik DNS'sini etkinleştirin (aşağıya bakın) ya da adları her bir
   bilgisayarın hosts dosyasına ekleyin:

   ```
   192.168.1.50 burokat.lan cloud.burokat.lan office.burokat.lan erp.burokat.lan cms.burokat.lan git.burokat.lan
   ```

   `192.168.1.50` değerini Bürokat ekranında gösterilen adresle değiştirin.
2. **Sertifikayı yükleyin.** `http://burokat.lan/ca.crt` adresini veya
   kontrol panelindeki **Sertifika** sayfasını açın ve cihazınız için belirtilen adımları izleyin.
   Tarayıcıların Bürokat'a güvenebilmesi için bu işlem her cihazda bir kez yapılmalıdır.
3. `https://burokat.lan` adresinde, kurulum sırasında seçtiğiniz şifre ile
   `admin` olarak **giriş yapın**. Kontrol panelinden kullanıcı ekleyebilir ve
   her birinin hangi uygulamaları kullanabileceğini seçebilirsiniz.

| Adres                        | Uygulama                |
| ---------------------------- | ----------------------- |
| `https://burokat.lan`        | Gösterge paneli         |
| `https://cloud.burokat.lan`  | Dosyalar ve takvim      |
| `https://erp.burokat.lan`    | CRM ve muhasebe         |
| `https://cms.burokat.lan`    | İçerik yönetimi         |
| `https://git.burokat.lan`    | Git (SSH port 2222)  |

### Yerleşik DNS (isteğe bağlı)

Makinenin konsolunda veya SSH üzerinden `admin` olarak oturum açın,
`sudo` komutuyla `/var/lib/burokat/.env` dosyasını açın, bu iki satırın başındaki
`#` işaretini kaldırın ve makinenin adresini girin:

```
COMPOSE_PROFILES=dns
BUROKAT_LAN_IP=192.168.1.50
```

Ardından şunu çalıştırın:

```bash
sudo firewall-cmd --permanent --add-service=dns && sudo firewall-cmd --reload
sudo burokat restart
```

Son olarak, yönlendiricinizin DHCP “DNS sunucusu” ayarını bu cihazın adresine ayarlayın. Böylece ağdaki tüm cihazlar Bürokat'ı adıyla bulabilir.

## Makineye Bakım

Konsolda veya SSH üzerinden `admin` olarak oturum açın:

| Komut                          | Ne işe yarar                                 |
| ------------------------------ | ------------------------------------------ |
| `sudo burokat info`            | Adres, sürüm ve bileşenlerin konumları     |
| `sudo burokat status`          | Hizmetlerin ve uygulamaların çalışıp çalışmadığı |
| `sudo burokat logs [app]`      | Son günlük mesajları                       |
| `sudo burokat restart`         | Tüm uygulamaları yeniden başlat                          |
| `sudo burokat backup`          | Hemen yedekleme yap                         |
| `sudo burokat upgrade FILE`    | Güncelleme dosyasını yükle                    |
| `sudo burokat rollback`        | Önceki sürüme geri dön           |

Yedeklemeler her gece 02:30'da gerçekleştirilir ve `/var/backups/burokat` dizininde saklanır.
Bunları düzenli olarak başka bir yere kopyalayın. Aynı diskteki bir yedekleme,
disk arızalandığında sizi korumaz.

## Güncelleme

Daha yeni sürümlerde, ISO dosyasının yanında `burokat-os-<sürüm>.ociarchive` adlı bir güncelleme dosyası bulunur.
Yeniden yüklemenize gerek yoktur. Dosyayı makineye kopyalayın (örneğin
bir USB belleğe), ardından şu komutu çalıştırın:

```bash
sudo burokat upgrade /burokat-os-<sürüm>.ociarchive'in yolu
sudo systemctl reboot
```

Verileriniz ve ayarlarınız korunur. Güncellemeden sonra bir sorun olursa,
`sudo burokat rollback` komutunu verip sistemi yeniden başlatarak önceki sürüme geri dönebilirsiniz.

## Faydalı bilgiler

- Saat dilimi Europe/Istanbul olarak, ağ ise DHCP olarak ayarlanmıştır. Yukarıdaki adların
  makineye yönlendirilmeye devam etmesi için yönlendiricinizde makineye sabit bir adres
  atayın.
- Güvenlik duvarı yalnızca SSH, HTTP, HTTPS ve SSH üzerinden Git’e (2222 numaralı bağlantı noktası) izin verir.
