# رفع المشروع على GitHub من الماك

الخطوات دي بتفترض إن مجلد المشروع عندك اسمه `number-one-odoo` وجواه `README.md` و`.gitignore` ومجلد `data/`.

## 1. افتح Terminal وروح لمجلد المشروع

```bash
cd ~/Documents/number-one-odoo
```

## 2. جهّز الريبو على جهازك

```bash
git init
git add .
git commit -m "Number One — Odoo 20 project docs and import files"
git branch -M main
```

قبل الـcommit، اتأكد إن مفيش dump داخل:

```bash
git status
```

لو لقيت `dump.sql` أو `filestore/` في القايمة، متكملش: راجع `.gitignore` الأول.

## 3. اعمل ريبو فاضي على GitHub

افتح `github.com/new` واعمل الآتي:

- الاسم: `number-one-odoo`
- الخصوصية: **Private**
- من غير README ولا .gitignore (خليهم فاضيين، لأنهم موجودين عندك)

## 4. اربط وارفع

بدّل `USERNAME` باسم حسابك:

```bash
git remote add origin https://github.com/USERNAME/number-one-odoo.git
git push -u origin main
```

## 5. اتأكد إن الرفع تم

```bash
git remote -v
git log --oneline
```

ولو فتحت صفحة الريبو على GitHub ولقيت الملفات، خلاص.

## ملاحظات مهمة

- **الباسورد مش هينفع.** GitHub بيطلب Personal Access Token: من `Settings` ← `Developer settings` ← `Personal access tokens` ← `Tokens (classic)` ← `Generate new token`، واختار صلاحية `repo`، وحط التوكن مكان الباسورد لما يطلبه.
- بديل أسهل: نزّل GitHub CLI من `cli.github.com`، وبعدها `gh auth login` مرة واحدة، وبعدها `gh repo create number-one-odoo --private --source=. --push`.
- لو ظهر `remote origin already exists`: استخدم `git remote set-url origin https://github.com/USERNAME/number-one-odoo.git`.
- لو ظهر إن ملف أكبر من 100 ميجا: هو غالبًا dump أو فيديو، وشيله من الـcommit بـ `git rm --cached اسم-الملف`، وبعدين ضيفه لـ`.gitignore` واعمل commit تاني.
- لو غلطت وعملت commit لحاجة كبيرة، ممكن تبدأ نضيف: `rm -rf .git` وبعدها من الخطوة 2 تاني.
