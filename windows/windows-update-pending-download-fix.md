# Windows Update "Pending download" / Yükləmə Düyməsinin Bloklanması Həlli
# Fixing Stuck Windows Update "Pending download" / Disabled Download Button

> **Kateqoriya / Category:** Windows  
> **Səviyyə / Level:** Başlanğıc – Orta / Beginner – Intermediate  
> **Təsir dairəsi / Scope:** Windows 10 / Windows 11  

---

## 🇦🇿 Azərbaycan dili

### Problem
Windows Update "Pending download" (Yükləmə gözlənilir) statusunda ilişib qalır, bəzən isə **Download** düyməsi deaktiv (boz) olur və yenilənmə başlamır.

### Əlamətlər
- Yenilənmə statusu uzun müddət `Pending download` olaraq qalır.
- **Download** düyməsi sıxılmır (disabled).
- Xidməti (service) dayandırıb yenidən başlatmaq problemi aradan qaldırmır.

---

### Həll Addımları

#### 1. Qısa yol: "Pick a date" → "Resume" (Ən sürətli üsul)
Əvvəlcə sistem fayllarına toxunmadan bu üsulu yoxlayın — əksər hallarda dərhal kilidi açır:

1. **Settings** → **Windows Update** bölməsinə keçin.
2. **Pause updates** (Yenilənmələri dayandır) hissəsində **Pick a date** (Tarix seçin) seçimini edin və istənilən gələcək tarixi seçin.
3. Bir neçə saniyə gözləyin, sonra **Resume updates** (Yenilənmələri davam etdir) düyməsini sıxın.
4. Statusu və **Download** düyməsinin aktivləşdiyini yoxlayın.

---

#### 2. Digər üsullar (Qısa yol kömək etməsə)

##### A. Metered Connection (Limitli bağlantı) rejimini söndürün
1. **Settings** → **Network & internet** → **Wi-Fi** (və ya **Ethernet**) → qoşulduğunuz şəbəkənin adına klikləyin.
2. **Metered connection** seçimini **Off** edin.
3. Windows Update səhifəsinə qayıdıb yenidən yoxlayın.

##### B. BITS və Windows Update xidmətlərini yoxlayın
1. `Win + R` basın, `services.msc` yazıb **Enter** sıxın.
2. Aşağıdakı xidmətlərin **Running** və **Startup type** hissəsinin düzgün olduğundan əmin olun:
   - **Windows Update** (`wuauserv`) — *Manual* və ya *Automatic*
   - **Background Intelligent Transfer Service** (`BITS`) — *Manual* və ya *Automatic*
   - **Cryptographic Services** (`CryptSvc`) — *Automatic*
3. Hər hansı biri dayandırılıbsa, üzərinə sağ klik edib **Start** və ya **Restart** edin.

##### C. `SoftwareDistribution` və `catroot2` keşini sıfırlayın
Əgər yuxarıdakı üsullar işə yaramazsa, **Command Prompt (Admin)** açaraq aşağıdakı komandaları ardıcıllıqla icra edin:

```cmd
net stop wuauserv
net stop cryptSvc
net stop bits
net stop msiserver

ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
ren C:\Windows\System32\catroot2 catroot2.old

net start wuauserv
net start cryptSvc
net start bits
net start msiserver
```

Komandalar bitdikdən sonra kompüteri **Restart** edin və **Windows Update** bölməsində yenidən yoxlayın.

---

### Yoxlama (Verification)
- Windows Update səhifəsində **Download** düyməsi aktivdir.
- Yenilənmə `Pending download` mərhələsini keçərək `Downloading - X%` statusuna düşür.

---

## 🇬🇧 English

### Problem
Windows Update gets stuck on **Pending download**, or the **Download** button becomes grayed out / disabled and refuses to start.

### Symptoms
- Update status remains on `Pending download` indefinitely.
- The **Download** button is unresponsive or disabled.
- Simply stopping and starting the Windows Update service does not clear the stuck state.

---

### Troubleshooting Steps

#### 1. Quick Fix: "Pick a date" → "Resume" (Try This First)
This resets the update queue state without touching system folders and resolves the issue in many cases:

1. Go to **Settings** → **Windows Update**.
2. Under **Pause updates**, choose **Pick a date** and select any future date.
3. Wait a few seconds, then click **Resume updates**.
4. Check if the queue refreshes and the **Download** button becomes active.

---

#### 2. Alternative Methods (If the Quick Fix Doesn't Work)

##### A. Turn Off Metered Connection
1. Go to **Settings** → **Network & internet** → **Wi-Fi** (or **Ethernet**) → select your active connection.
2. Toggle **Metered connection** to **Off**.
3. Return to Windows Update and check again.

##### B. Check BITS and Related Services
1. Press `Win + R`, type `services.msc`, and press **Enter**.
2. Verify the following services are running properly:
   - **Windows Update** (`wuauserv`) — *Manual* or *Automatic*
   - **Background Intelligent Transfer Service** (`BITS`) — *Manual* or *Automatic*
   - **Cryptographic Services** (`CryptSvc`) — *Automatic*
3. Right-click any stopped service and select **Start** or **Restart**.

##### C. Reset `SoftwareDistribution` and `catroot2` Caches
If the update is still stuck, open **Command Prompt as Administrator** and run the following commands in order:

```cmd
net stop wuauserv
net stop cryptSvc
net stop bits
net stop msiserver

ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
ren C:\Windows\System32\catroot2 catroot2.old

net start wuauserv
net start cryptSvc
net start bits
net start msiserver
```

Restart the PC and re-check **Windows Update**.

---

### Verification
- The **Download** button is clickable again.
- The update progresses past `Pending download` into `Downloading - X%`.
