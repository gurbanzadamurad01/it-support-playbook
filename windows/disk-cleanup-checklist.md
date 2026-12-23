# Windows Disk Cleanup Checklist / Windows Disk Təmizliyi Yoxlama Siyahısı

| | |
|---|---|
| **Category / Kateqoriya** | Windows |
| **OS / Device — ƏS / Cihaz** | Windows 10 / 11 (also Server 2016+) |
| **Difficulty / Çətinlik** | Easy–Medium / Asan–Orta |
| **Admin rights / Admin hüquqları** | Partly — some steps need Administrator ⚠️ / Qismən — bəzi addımlar Administrator tələb edir ⚠️ |

---

## 🧩 Problem / Symptoms — Problem / Simptomlar

**🇬🇧 EN:** The system drive (usually `C:`) is full or nearly full. Windows shows a **red bar** in File Explorer, updates fail for lack of space, apps crash, temp files won't write, or you see *"Low Disk Space"* warnings. You need a safe, repeatable routine to reclaim gigabytes without breaking anything.

**🇦🇿 AZ:** Sistem diski (adətən `C:`) dolu və ya demək olar ki, doludur. Windows File Explorer-də **qırmızı zolaq** göstərir, yer çatışmazlığına görə yeniləmələr uğursuz olur, proqramlar çökür, temp faylları yazılmır və ya *"Low Disk Space"* xəbərdarlığı görürsən. Heç nəyi pozmadan gigabaytlarla yer qazanmaq üçün təhlükəsiz, təkrarlana bilən bir üsul lazımdır.

---

## 🧰 Required Apps / Tools — Lazımi Proqramlar / Alətlər

**🇬🇧 EN:**
- **Built-in only (steps 1–5):** File Explorer, `cleanmgr` (Disk Cleanup), Command Prompt / PowerShell — already in Windows.
- **Driver Store Explorer (RAPR.exe)** — free, open-source tool to remove old/duplicate drivers. Download: https://github.com/lostindark/DriverStoreExplorer/releases
- *(Optional)* **WizTree** or **TreeSize Free** — to visually find what's eating space.

**🇦🇿 AZ:**
- **Yalnız daxili (addım 1–5):** File Explorer, `cleanmgr` (Disk Cleanup), Command Prompt / PowerShell — artıq Windows-dadır.
- **Driver Store Explorer (RAPR.exe)** — köhnə/təkrar drayverləri silmək üçün pulsuz, açıq mənbəli alət. Yüklə: https://github.com/lostindark/DriverStoreExplorer/releases
- *(İxtiyari)* **WizTree** və ya **TreeSize Free** — yeri nəyin tutduğunu vizual tapmaq üçün.

---

## 💻 Commands — Əmrlər

> ⚠️ These delete temporary files. Close open apps first. / Bunlar müvəqqəti faylları silir. Əvvəlcə açıq proqramları bağla.

**Open the user temp folder (CMD or Win+R):**
```cmd
%temp%
```

**Open the system temp folder (CMD or Win+R):**
```cmd
temp
```
> This opens `C:\Windows\Temp`. / Bu `C:\Windows\Temp` qovluğunu açır.

**Open the Prefetch folder (Win+R):**
```cmd
prefetch
```
> Full path: `C:\Windows\Prefetch`. / Tam yol: `C:\Windows\Prefetch`.

**Clear temp folders from the command line (⚠️ Run as Administrator / Administrator kimi işə sal):**
```cmd
del /s /q /f "%temp%\*"
del /s /q /f "C:\Windows\Temp\*"
del /s /q /f "C:\Windows\Prefetch\*"
```

**PowerShell equivalent (⚠️ Run as Administrator):**
```powershell
Remove-Item -Path "$env:TEMP\*"          -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "C:\Windows\Temp\*"    -Recurse -Force -ErrorAction SilentlyContinue
Remove-Item -Path "C:\Windows\Prefetch\*" -Recurse -Force -ErrorAction SilentlyContinue
```

**Launch Disk Cleanup for the C: drive:**
```cmd
cleanmgr /d C:
```

**Run Disk Cleanup fully automated (uses a saved profile — see step 4):**
```cmd
cleanmgr /sagerun:1
```

**Check free space before & after (PowerShell):**
```powershell
Get-PSDrive C | Select-Object Used, Free
```

---

## 🪜 Step-by-Step Resolution — Addım-addım Həll

### 🇬🇧 EN

1. **Check current free space.** Open File Explorer → **This PC** and note the free space on `C:`, or run `Get-PSDrive C` in PowerShell. This is your baseline.

2. **Clear the user temp folder.** Press **Win + R**, type `%temp%`, press Enter. Select all (**Ctrl + A**) → **Delete**. Files currently in use will be skipped — that's normal; click **Skip**.

3. **Clear the system temp folder.** Press **Win + R**, type `temp`, press Enter (this opens `C:\Windows\Temp` and may prompt for Administrator access — click **Continue**). Select all → **Delete**.

4. **Clear Prefetch.** Press **Win + R**, type `prefetch`, press Enter → **Continue** on the Administrator prompt. Select all → **Delete**. *(Prefetch rebuilds itself automatically; this is safe.)*

5. **Run Disk Cleanup (`cleanmgr`).**
   - Press **Win + R**, type `cleanmgr`, press Enter → choose `C:`.
   - Click **Clean up system files** (⚠️ needs Administrator) to unlock bigger items.
   - Tick: **Windows Update Cleanup**, **Temporary files**, **Delivery Optimization Files**, **Recycle Bin**, **Thumbnails**, **Previous Windows installation(s)** (the `Windows.old` folder, often several GB).
   - Click **OK → Delete Files**.
   - *(Optional)* To reuse these choices later, run `cleanmgr /sageset:1`, tick your items, then clean anytime with `cleanmgr /sagerun:1`.

6. **Remove old drivers with Driver Store Explorer (RAPR).** The Windows Driver Store (`C:\Windows\System32\DriverStore`) keeps every driver version ever installed — this can grow to many GB.
   - Download and extract **Driver Store Explorer (RAPR.exe)**.
   - Right-click **RAPR.exe → Run as administrator** (⚠️ required).
   - Click the **"Select Old Drivers"** button — it auto-ticks superseded/duplicate driver packages while keeping the newest in use.
   - Tick **Force Deletion** only if a normal delete fails.
   - Click **Delete Driver(s)** and confirm.

7. **Empty the Recycle Bin** (if not already cleared by `cleanmgr`): right-click **Recycle Bin → Empty Recycle Bin**.

8. **Re-check free space** (step 1 again) and confirm you reclaimed space. Reboot if Windows Update Cleanup asks for it.

### 🇦🇿 AZ

1. **Hazırkı boş yeri yoxla.** File Explorer → **This PC** aç və `C:`-dəki boş yeri qeyd et, və ya PowerShell-də `Get-PSDrive C` işə sal. Bu sənin başlanğıc nöqtəndir.

2. **İstifadəçi temp qovluğunu təmizlə.** **Win + R** bas, `%temp%` yaz, Enter. Hamısını seç (**Ctrl + A**) → **Delete**. Hazırda istifadədə olan fayllar keçiləcək — bu normaldır; **Skip** bas.

3. **Sistem temp qovluğunu təmizlə.** **Win + R** bas, `temp` yaz, Enter (bu `C:\Windows\Temp` açır və Administrator girişi istəyə bilər — **Continue** bas). Hamısını seç → **Delete**.

4. **Prefetch-i təmizlə.** **Win + R** bas, `prefetch` yaz, Enter → Administrator sorğusunda **Continue**. Hamısını seç → **Delete**. *(Prefetch avtomatik yenidən qurulur; bu təhlükəsizdir.)*

5. **Disk Cleanup (`cleanmgr`) işə sal.**
   - **Win + R** bas, `cleanmgr` yaz, Enter → `C:` seç.
   - Daha böyük elementləri açmaq üçün **Clean up system files** bas (⚠️ Administrator tələb edir).
   - İşarələ: **Windows Update Cleanup**, **Temporary files**, **Delivery Optimization Files**, **Recycle Bin**, **Thumbnails**, **Previous Windows installation(s)** (`Windows.old` qovluğu, çox vaxt bir neçə GB).
   - **OK → Delete Files** bas.
   - *(İxtiyari)* Bu seçimləri sonra təkrar istifadə etmək üçün `cleanmgr /sageset:1` işə sal, elementləri işarələ, sonra istənilən vaxt `cleanmgr /sagerun:1` ilə təmizlə.

6. **Driver Store Explorer (RAPR) ilə köhnə drayverləri sil.** Windows Driver Store (`C:\Windows\System32\DriverStore`) quraşdırılmış hər drayver versiyasını saxlayır — bu bir neçə GB-a qədər böyüyə bilər.
   - **Driver Store Explorer (RAPR.exe)** yüklə və çıxart.
   - **RAPR.exe**-ə sağ klik → **Run as administrator** (⚠️ tələb olunur).
   - **"Select Old Drivers"** düyməsinə bas — ən yenisini saxlayaraq köhnəlmiş/təkrar drayver paketlərini avtomatik işarələyir.
   - Yalnız adi silmə uğursuz olarsa **Force Deletion** işarələ.
   - **Delete Driver(s)** bas və təsdiq et.

7. **Zibil qutusunu boşalt** (əgər `cleanmgr` artıq təmizləməyibsə): **Recycle Bin**-ə sağ klik → **Empty Recycle Bin**.

8. **Boş yeri yenidən yoxla** (addım 1-i təkrarla) və yer qazandığını təsdiq et. Windows Update Cleanup tələb edərsə, yenidən başlat.

---

## ✅ Verification / Warnings — Yoxlama / Xəbərdarlıqlar

**🇬🇧 EN:**
- **Verify:** Compare free space before (step 1) and after (step 8) — e.g. `Get-PSDrive C`. On a neglected machine this routine commonly recovers **5–30 GB** (more if `Windows.old` or a large Driver Store was present).
- **⚠️ Warnings:**
  - **Windows.old** (Previous Windows installation) lets you roll back a feature update for ~10 days. Only delete it if the current build is stable.
  - **Driver Store:** never force-delete the driver currently in use for a device. "Select Old Drivers" is safe because it keeps the active version — avoid manually ticking everything.
  - **Prefetch/Temp:** deleting these is safe; Windows rebuilds them. The next app launch may be slightly slower once as Prefetch repopulates.
  - **Do NOT** delete `C:\Windows\WinSxS` manually — only clean it via `cleanmgr` / `DISM`.
  - Create a restore point before large driver removals on production machines.

**🇦🇿 AZ:**
- **Yoxla:** Boş yeri əvvəl (addım 1) və sonra (addım 8) müqayisə et — məs. `Get-PSDrive C`. Baxımsız kompüterdə bu üsul adətən **5–30 GB** qaytarır (`Windows.old` və ya böyük Driver Store varsa, daha çox).
- **⚠️ Xəbərdarlıqlar:**
  - **Windows.old** (Əvvəlki Windows quraşdırması) ~10 gün ərzində feature yeniləməni geri qaytarmağa imkan verir. Yalnız cari build sabitdirsə sil.
  - **Driver Store:** cihaz üçün hazırda istifadə olunan drayveri heç vaxt məcburi silmə. "Select Old Drivers" təhlükəsizdir, çünki aktiv versiyanı saxlayır — hər şeyi əl ilə işarələməkdən çəkin.
  - **Prefetch/Temp:** bunları silmək təhlükəsizdir; Windows onları yenidən qurur. Prefetch yenidən dolana qədər növbəti proqram açılışı bir dəfə bir qədər yavaş ola bilər.
  - `C:\Windows\WinSxS`-i əl ilə **SİLMƏ** — onu yalnız `cleanmgr` / `DISM` vasitəsilə təmizlə.
  - Production kompüterlərində böyük drayver silmələrindən əvvəl bərpa nöqtəsi yarat.

---

*Contributed by / Töhfə verən: IT Support Playbook maintainers*
