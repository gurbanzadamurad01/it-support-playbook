# 🤝 Contributing Guide / Töhfə Təlimatı

Thank you for helping build the IT Support Playbook! / IT Support Playbook-u qurmağa kömək etdiyin üçün təşəkkürlər!

---

## 🇬🇧 English

### Two ways to contribute

#### Option A — GitHub Web Editor (easiest, no tools)
1. Go to the folder that fits your topic (e.g. `windows/`, `network/`).
2. Click **Add file → Create new file**.
3. Name the file using lowercase hyphens, e.g. `outlook-stuck-outbox.md`.
4. Paste the content from the [solution template](templates/solution-template.md) and fill it in.
5. Scroll down → **Propose new file** → **Create pull request**.

#### Option B — Pull Request (for Git users)
```bash
# 1. Fork and clone
git clone https://github.com/<your-username>/it-support-playbook.git
cd it-support-playbook

# 2. Create a branch
git checkout -b add-outlook-outbox-fix

# 3. Create your file from the template
cp templates/solution-template.md email-office/outlook-stuck-outbox.md

# 4. Edit, then commit and push
git add .
git commit -m "Add: fix for Outlook messages stuck in Outbox"
git push origin add-outlook-outbox-fix
```
Then open a Pull Request on GitHub.

#### Option C — Issue Form (no file needed)
Prefer a form? Open a [New Solution issue](../../issues/new?template=new-solution.yml) and a maintainer will convert it into a file.

### 📁 File naming rules
- Use **`lowercase-with-hyphens.md`** — no spaces, no capitals, no Azerbaijani special characters (ə, ğ, ı...) in file names.
- Be descriptive: ✅ `printer-offline-after-restart.md` ❌ `fix1.md`
- One problem per file.
- Put the file in the **correct category folder**.

### ✅ Quality checklist (before you submit)
- [ ] Follows the [solution template](templates/solution-template.md) structure.
- [ ] Both **English and Azerbaijani** sections are filled.
- [ ] Every command is **tested** and works.
- [ ] Sensitive data is **masked** (see Security Rules below).
- [ ] **Administrator rights** are noted where required.
- [ ] Verification step explains how to confirm the fix.

---

### 🔒 Security Rules

These are **mandatory**. PRs that break them will be asked for changes.

1. **Mask IP addresses** → use `192.168.x.x`, `10.0.0.X`, or `<router-ip>` instead of real IPs.
2. **Never post passwords, PINs, or API keys** → use `<password>`, `<api-key>`, `********`.
3. **Remove client / company names** → use `<client>`, `Company A`, `<customer-domain>`.
4. **Strip serial numbers, MAC addresses, licenses, and hostnames** → `<serial>`, `AA:BB:CC:DD:EE:FF`, `<pc-name>`.
5. **Flag Administrator rights** → clearly write **⚠️ Requires Administrator rights** before any command that needs elevation.
6. **Test every command first** → never post a command you haven't run. State the OS/version you tested on.
7. **Warn about destructive steps** → deleting files, editing the registry, or formatting must carry a ⚠️ warning and a backup note.

---

## 🇦🇿 Azərbaycanca

### Töhfə vermək üçün iki yol

#### Variant A — GitHub Veb Redaktoru (ən asan, alət lazım deyil)
1. Mövzuna uyğun qovluğa keç (məs. `windows/`, `network/`).
2. **Add file → Create new file** düyməsinə bas.
3. Faylı kiçik hərflər və defislə adlandır, məs. `outlook-stuck-outbox.md`.
4. [Həll şablonundan](templates/solution-template.md) məzmunu yapışdır və doldur.
5. Aşağı düş → **Propose new file** → **Create pull request**.

#### Variant B — Pull Request (Git istifadəçiləri üçün)
```bash
# 1. Fork et və klonla
git clone https://github.com/<istifadeci-adi>/it-support-playbook.git
cd it-support-playbook

# 2. Branch yarat
git checkout -b add-outlook-outbox-fix

# 3. Şablondan fayl yarat
cp templates/solution-template.md email-office/outlook-stuck-outbox.md

# 4. Redaktə et, sonra commit və push et
git add .
git commit -m "Add: Outlook Outbox-da ilişən mesajların həlli"
git push origin add-outlook-outbox-fix
```
Sonra GitHub-da Pull Request aç.

#### Variant C — Issue Forması (fayl lazım deyil)
Forma daha rahatdır? [Yeni Həll issue](../../issues/new?template=new-solution.yml) aç, admin onu fayla çevirəcək.

### 📁 Fayl adlandırma qaydaları
- **`lowercase-with-hyphens.md`** istifadə et — boşluq yox, böyük hərf yox, fayl adında Azərbaycan hərfləri (ə, ğ, ı...) yox.
- Təsviredici ol: ✅ `printer-offline-after-restart.md` ❌ `fix1.md`
- Hər fayla bir problem.
- Faylı **düzgün kateqoriya qovluğuna** qoy.

### ✅ Keyfiyyət yoxlaması (göndərməzdən əvvəl)
- [ ] [Həll şablonu](templates/solution-template.md) quruluşuna uyğundur.
- [ ] Həm **İngilis, həm Azərbaycan** bölmələri doldurulub.
- [ ] Hər əmr **yoxlanılıb** və işləyir.
- [ ] Həssas məlumat **gizlədilib** (aşağıdakı Təhlükəsizlik Qaydalarına bax).
- [ ] **Administrator hüquqları** lazım olan yerdə qeyd edilib.
- [ ] Yoxlama addımı həllin təsdiqini izah edir.

---

### 🔒 Təhlükəsizlik Qaydaları

Bunlar **məcburidir**. Onları pozan PR-lar üçün dəyişiklik istəniləcək.

1. **IP ünvanlarını gizlət** → real IP əvəzinə `192.168.x.x`, `10.0.0.X`, və ya `<router-ip>` istifadə et.
2. **Heç vaxt parol, PIN və ya API açarı yazma** → `<parol>`, `<api-key>`, `********` istifadə et.
3. **Müştəri / şirkət adlarını sil** → `<müştəri>`, `Şirkət A`, `<customer-domain>` istifadə et.
4. **Seriya nömrələri, MAC ünvanları, lisenziyalar və hostname-ləri çıxar** → `<serial>`, `AA:BB:CC:DD:EE:FF`, `<pc-adi>`.
5. **Administrator hüquqlarını qeyd et** → elevasiya tələb edən əmrdən əvvəl aydın şəkildə **⚠️ Administrator hüquqları tələb olunur** yaz.
6. **Əvvəlcə hər əmri yoxla** → işə salmadığın əmri heç vaxt yazma. Hansı OS/versiyada yoxladığını qeyd et.
7. **Təhlükəli addımlar barədə xəbərdarlıq et** → faylların silinməsi, reyestrin redaktəsi və ya formatlama ⚠️ xəbərdarlıq və ehtiyat nüsxə qeydi daşımalıdır.
