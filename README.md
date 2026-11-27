# Drawing check

Checks reinforcement, formwork and general-arrangement drawings (DWG / DXF) for errors and writes

- an **Excel report**: one row per finding, with the bar schedule and the callouts exactly as the
  program read them, so every finding can be traced back;
- a **marked-up copy** of the drawing: a ring and a numbered note at each finding, on a red
  `KONTROL` layer. The numbers match the report's rows.

Among other things it checks the bar schedule's arithmetic, the callouts against the schedule,
typed-over dimensions and dimension chains, lap lengths, bar lengths against the concrete, level
marks, coordinates, and the sheet's texts and title block. A whole folder can be checked as one
set, its drawings also against each other. In English or Turkish.

**Türkçe:** [aşağıda](#türkçe).

This repository holds only the installers. The source code is not public.

## Download and install

1. Open the [latest release](https://github.com/Thorindiel-Inc/DrawingCheck_Releases/releases/latest)
   and download `DrawingCheck-Setup-<version>.exe` under **Assets**.
2. Run it. It installs for the current user (no administrator rights needed), with a Start-menu
   shortcut and, if ticked, one on the desktop.
3. Windows may say the publisher is unknown: the Setup is not code-signed. Choose
   **More info**, then **Run anyway**.

Needs Windows. Checking a DWG needs AutoCAD 2013 or newer on the same PC (the program uses its
console in the background; AutoCAD's window does not open). A DXF needs nothing else.

## Updates

When it starts, and every 6 hours while it stays open, the installed program asks this repository
whether there is a newer version. If there is, it asks you before it downloads and installs it;
without internet nothing happens. **Check for updates** in the window's header looks at once and
always says what it found: a newer version, that yours is the newest, or why it could not look.
Versions before 0.8.1 have no such button and look only when they start.

What changed in each version is in the notes of each release, and the program shows the newest
changes on its first start after an update.

## Your drawings stay on your PC

The checks run fully offline: no drawing, report or file name is sent anywhere. The question about
updates carries nothing about drawings, the user or the PC. A drawing is only read, never changed:
a DWG is copied to a private temporary folder before AutoCAD opens it, and the report and the
marked-up copy go to a folder of their own (`Documents\DrawingCheck\` unless you choose another).

## Alpha

Versions 0.x are alpha: a new version may change what is reported as an error. Read the release
notes before comparing with an older check.

The program reports what it finds; it does not approve a drawing. A drawing with no finding is not
thereby correct, and a finding may be a false alarm. Every drawing and every finding must be
checked by a qualified engineer.

All rights reserved. The licence terms are shown by the installer.

---

## Türkçe

Donatı, kalıp ve genel yerleşim çizimlerini (DWG / DXF) hatalara karşı kontrol eder ve şunları
yazar:

- bir **Excel raporu**: her bulgu bir satır; programın okuduğu haliyle metraj tablosu ve donatı
  açıklamaları da içindedir, böylece her bulgunun nereden geldiği izlenebilir;
- çizimin **işaretli kopyası**: her bulgunun yerinde bir halka ve numaralı bir not, kırmızı
  `KONTROL` katmanında. Numaralar rapordaki satırlarla aynıdır.

Başka kontrollerin yanında metraj tablosunun hesaplarını, açıklamaları tabloya karşı, üzerine
yazılmış ölçüleri ve ölçü zincirlerini, bindirme boylarını, donatı boylarını betona karşı, kot
işaretlerini, koordinatları, paftanın yazılarını ve antedini kontrol eder. Bir klasör tek bir set
olarak kontrol edilebilir; çizimleri birbirleriyle de karşılaştırılır. Türkçe veya İngilizce.

Bu depoda yalnızca kurulum dosyaları vardır; kaynak kodu açık değildir.

### İndirme ve kurulum

1. [Son sürümü](https://github.com/Thorindiel-Inc/DrawingCheck_Releases/releases/latest) açın ve
   **Assets** altından `DrawingCheck-Setup-<sürüm>.exe` dosyasını indirin.
2. Çalıştırın. Yalnızca o kullanıcı için kurulur (yönetici yetkisi gerekmez); Başlat menüsüne ve,
   işaretlenirse, masaüstüne kısayol koyar.
3. Windows yayımcının bilinmediğini söyleyebilir: kurulum dosyası kod imzalı değildir.
   **Ek bilgi**'yi, sonra **Yine de çalıştır**'ı seçin.

Windows gerekir. DWG kontrolü için aynı bilgisayarda AutoCAD 2013 veya daha yenisi gerekir
(program arka planda AutoCAD'in konsolunu kullanır; AutoCAD penceresi açılmaz). DXF için başka bir
şey gerekmez.

### Güncellemeler

Kurulu program açılırken ve açık kaldığı sürece 6 saatte bir bu depoya daha yeni bir sürüm olup
olmadığını sorar. Varsa, indirip kurmadan önce size sorar; internet yoksa bir şey olmaz.
Pencerenin başlığındaki **Güncellemeleri denetle** düğmesi hemen bakar ve ne bulduğunu her zaman
söyler: yeni bir sürüm, sizinkinin en yeni olduğu ya da neden bakamadığı. 0.8.1'den önceki
sürümlerde bu düğme yoktur; onlar yalnızca açılırken bakar.

Her sürümde neyin değiştiği o sürümün notlarındadır; program güncellemeden sonraki ilk açılışta en
yeni değişiklikleri gösterir.

### Çizimleriniz bilgisayarınızda kalır

Kontroller tamamen çevrimdışı çalışır: hiçbir çizim, rapor ya da dosya adı bir yere gönderilmez.
Güncelleme sorusu çizimler, kullanıcı ya da bilgisayar hakkında hiçbir şey taşımaz. Çizim yalnızca
okunur, hiç değiştirilmez: DWG, AutoCAD açmadan önce özel bir geçici klasöre kopyalanır; rapor ve
işaretli kopya kendi klasörlerine yazılır (başka bir yer seçmezseniz `Belgeler\DrawingCheck\`).

### Alfa

0.x sürümleri alfadır: yeni bir sürüm neyin hata sayıldığını değiştirebilir. Eski bir kontrolle
karşılaştırmadan önce sürüm notlarını okuyun.

Program bulduğunu bildirir; bir çizimi onaylamaz. Bulgu çıkmaması çizimin doğru olduğu anlamına
gelmez; bir bulgu da yanlış alarm olabilir. Her çizim ve her bulgu yetkin bir mühendis tarafından
kontrol edilmelidir.

Tüm hakları saklıdır. Lisans koşullarını kurulum programı gösterir.
