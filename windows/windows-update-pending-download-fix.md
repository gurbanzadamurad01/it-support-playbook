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
