# Sistem Auditi və İnventarizasiya: Belarc Advisor / System Audit & Inventory: Belarc Advisor

> **Lisenziya Xəbərdarlığı / License Notice:** Belarc Advisor yalnız **şəxsi istifadə** üçün pulsuzdur. Korporativ, təhsil, hərbi və ya dövlət qurumlarında çoxlu kompüterdə istifadəsi qadağandır. Bu repozitoriyada quraşdırıcı (`.exe`) faylı saxlanılmır — yalnız rəsmi yükləmə səhifəsinə link verilir.
>
> Belarc Advisor is free for **personal use only**. Use on multiple PCs in a corporate, educational, military, or government installation is prohibited. This repository does not host the installer (`.exe`) — only links to the official download page are provided.

---

## 🇦🇿 Azərbaycan dili

### Problem / Məqsəd
Kompüterin aparat (hardware) və proqram (software) təminatının tam siyahısını çıxarmaq, çatışmayan Microsoft təhlükəsizlik yeniləmələrini (hotfixes) görmək, antivirus statusunu yoxlamaq və şəbəkə inventarını tək bir lokal hesabatda toplamaq.

### Tələblər və Məlumat
* **Əməliyyat sistemləri:** Windows 11, 10, 8.1, 8, 7 və Windows Server 2022, 2019, 2016, 2012 R2, 2012, 2008 R2 (32-bit və 64-bit).
* **Rəsmi səhifə:** [belarc.com/products/belarc-advisor](https://www.belarc.com/products/belarc-advisor)
* **Rəsmi yükləmə:** [belarc.com/products/belarc-advisor/download](https://www.belarc.com/products/belarc-advisor/download) *(yükləmə linkini almaq üçün e-poçt ünvanı tələb olunur)*
* **Məxfilik:** Toplanan bütün məlumatlar yalnız kompüterin özündə saxlanılır və heç bir veb serverə göndərilmir.

### Addım-addım İstifadə
1. Rəsmi yükləmə səhifəsindən quraşdırıcını e-poçt vasitəsilə əldə edin və quraşdırın.
2. Proqramı işə salın — skan bitdikdən sonra hesabat avtomatik olaraq lokal veb brauzerinizdə açılacaq.
3. Əgər hesabat brauzerdə avtomatik açılmasa, faylı əl ilə açın:
   * **64-bit Windows:** `C:\Program Files (x86)\Belarc\BelarcAdvisor\System\tmp\(COMPUTER_NAME).html`
   * **32-bit Windows:** `C:\Program Files\Belarc\BelarcAdvisor\System\tmp\(COMPUTER_NAME).html`
4. Hesabat faylına sağ klik edib **Open with** bölməsindən üstünlük verdiyiniz brauzeri seçin.

### Qeydlər və Alternativlər
* **Firewall:** Əgər firewall icazə tələb edərsə, `C:\Program Files (x86)\Belarc\BelarcAdvisor\BelarcAdvisor.exe` faylına icazə verin.
* **Yalnız hesabat üçündür:** Belarc Advisor çatışmayan yeniləmələri göstərir, lakin onları avtomatik quraşdırmır.
* **Hardware və sensor monitorinqi üçün:** Daha dərin texniki məlumat və real vaxt temperatur/sensor göstəriciləri lazımdırsa, **HWiNFO**, **CPU-Z** və ya **CrystalDiskInfo** (disk sağlamlığı üçün) istifadə edin.

---

## 🇬🇧 English

### Problem / Goal
Generate a detailed local profile of a Windows PC's installed software and hardware, network inventory, missing Microsoft hotfixes, anti-virus status, and security benchmarks in a single browser-based report.

### Requirements & Info
* **Operating Systems:** Windows 11, 10, 8.1, 8, 7, and Windows Server 2022, 2019, 2016, 2012 R2, 2012, 2008 R2 (32-bit and 64-bit).
* **Official Product Page:** [belarc.com/products/belarc-advisor](https://www.belarc.com/products/belarc-advisor)
* **Official Download Page:** [belarc.com/products/belarc-advisor/download](https://www.belarc.com/products/belarc-advisor/download) *(requires an email address to receive the download link)*
* **Privacy:** All PC profile information stays private on the local PC and is not sent to any web server.

### Step-by-Step Usage
1. Request the installer link from the official download page and install the application.
2. Launch Belarc Advisor — after scanning, the report opens automatically in your web browser.
3. If the report does not open automatically, locate the generated HTML file manually:
   * **64-bit Windows:** `C:\Program Files (x86)\Belarc\BelarcAdvisor\System\tmp\(COMPUTER_NAME).html`
   * **32-bit Windows:** `C:\Program Files\Belarc\BelarcAdvisor\System\tmp\(COMPUTER_NAME).html`
4. Right-click the file, select **Open with**, and choose your preferred browser.

### Notes & Alternatives
* **Firewall:** If your firewall prompts for Internet access, allow `C:\Program Files (x86)\Belarc\BelarcAdvisor\BelarcAdvisor.exe`.
* **Reporting only:** The tool identifies missing updates and benchmarks but does not automatically install fixes.
* **Hardware & Sensor Monitoring:** For deeper hardware details and real-time sensor/performance tracking, use **HWiNFO**, **CPU-Z**, or **CrystalDiskInfo** (for drive health).
