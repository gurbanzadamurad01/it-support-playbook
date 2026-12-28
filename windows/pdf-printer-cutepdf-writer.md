# Virtual PDF Printer: CutePDF Writer / Virtual PDF Printer: CutePDF Writer

> **Lisenziya Qeydi / License Notice:** CutePDF Writer həm **şəxsi, həm də kommersiya** istifadəsi üçün pulsuzdur (reklam və zərərli proqram yoxdur). Bu repozitoriyada quraşdırıcı (`.exe`) faylları saxlanılmır — yalnız rəsmi yükləmə səhifəsinə link verilir.
>
> CutePDF Writer is **free for both commercial and non-commercial use** (no adware, no malware). This repository does not host installer (`.exe`) files — only links to the official download page are provided.

---

## 🇬🇧 English

### Problem / Goal
Convert any printable document (Word, Excel, browser pages, ERP forms) directly to PDF from the Print dialog without uploading sensitive files online, with optional **256-bit AES password protection** and editable **Document Properties**.

### Requirements & Info
* **Operating Systems:** Windows Vista / 7 / 8 / 8.1 / 10 / 11 (32-bit / 64-bit / Arm64) and Windows Server 2008 / 2012 / 2016 / 2019 / 2022 / 2025 (including Terminal Server).
* **Official Page & Download:** [cutepdf.com/products/cutepdf/writer.asp](https://www.cutepdf.com/products/cutepdf/writer.asp)
* **Dependency:** CutePDF Writer v4.0 no longer bundles Ghostscript. You must also install a PS2PDF converter such as **Free Converter (GPL Ghostscript)** from the same page (or the latest AGPL/GPL Ghostscript build).

### Step-by-Step Installation & Usage
1. Download and install the **Free Converter** (Ghostscript / `converter.exe`) from the official page.
2. Download and install **CutePDF Writer** (`CuteWriter.exe`, Ver. 4.0).
3. Open any printable file and press **File > Print** (`Ctrl + P`).
4. Select **CutePDF Writer** as the printer (**Do Not** check *Print to File*) and click **Print**.
5. In the save dialog, name your PDF, optionally click **Document Properties...** or **Add Passwords...** (256-bit AES), and click **Save**.

### Quick Verification
* If the PDF save dialog opens and saves a readable `.pdf` file without errors, both CutePDF Writer and Ghostscript are configured correctly.

---

## 🇦🇿 Azərbaycan dili

### Problem / Məqsəd
Məxfi sənədləri onlayn saytlara yükləmədən istənilən proqramdan (Word, Excel, brauzer və s.) birbaşa **PDF**-ə çevirmək, lazım olduqda **256-bit AES şifrələmə ilə parol** qoymaq və **Document Properties** (sənəd xüsusiyyətlərini) dəyişmək.

### Tələblər və Məlumat
* **Əməliyyat sistemləri:** Windows Vista / 7 / 8 / 8.1 / 10 / 11 (32-bit / 64-bit / Arm64) və Windows Server 2008 / 2012 / 2016 / 2019 / 2022 / 2025 (Terminal Server daxil olmaqla).
* **Rəsmi səhifə və yükləmə:** [cutepdf.com/products/cutepdf/writer.asp](https://www.cutepdf.com/products/cutepdf/writer.asp)
* **Əlavə tələb:** 4.0 versiyasına Ghostscript daxil deyil — eyni səhifədən **Free Converter (GPL Ghostscript)** (və ya Ghostscript-in son versiyasını) ayrıca yükləyib quraşdırmaq lazımdır.

### Addım-addım Quraşdırma və İstifadə
1. Rəsmi səhifədən **Free Converter** (`converter.exe` / Ghostscript) faylını yükləyib quraşdırın.
2. Eyni səhifədən **CutePDF Writer** (`CuteWriter.exe`, Ver. 4.0) faylını yükləyib quraşdırın.
3. Çap oluna bilən istənilən faylı açıb **File > Print** (`Ctrl + P`) basın.
4. Printer siyahısından **CutePDF Writer** seçin (**Print to File** seçimini işarələməyin) və **Print** basın.
5. Açılan pəncərədə fayla ad verin, istəsəniz **Document Properties...** və ya **Add Passwords...** (256-bit AES) təyin edib **Save** edin.

### Yoxlama
* **Print** basdıqdan sonra PDF saxlama pəncərəsi açılır və yaradılan `.pdf` faylı xətasız oxunursa, quraşdırma düzgün tamamlanıb.
