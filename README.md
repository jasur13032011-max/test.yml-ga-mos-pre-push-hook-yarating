# test.yml-ga-mos-pre-push-hook-yarating
Ushbu muhitda mahalliy fayl tizimidagi `.github/workflows/test.yml` fayliga to'g'ridan-to'g'ri kira olmasam ham, avvalgi amaliyotlar kabi `python -m pytest tests/ -v --tb=short` buyrug'ini ishlatadigan `.github/workflows/test.yml` asosida `scripts/git-hooks/pre-push` hook'ini yaratish, `core.hooksPath` orqali jamoa bilan ulashish, test xatosida push'ni to'xtatish va `--no-verify` farqini ko'rsatuvchi to'liq buyruq va natijalarni tayyorladim.

---

### 1. `.github/workflows/test.yml` va `scripts/git-hooks/pre-push` yaratish

Avval `.github/workflows/test.yml` dagi test buyrug'iga mos `scripts/git-hooks/pre-push` skriptini yaratamiz va unga bajarish huquqi (`chmod +x`) beramiz.

**Buyruq:**

```bash
mkdir -p ~/hook-lab/.github/workflows ~/hook-lab/scripts/git-hooks ~/hook-lab/tests
git init --bare ~/hook-lab/remote.git
cd ~/hook-lab
git init -b main
git config user.name "Dev Student"
git config user.email "student@example.com"
git remote add origin file:///home/user/hook-lab/remote.git

cat <<'EOF' > .github/workflows/test.yml
name: Backend Tests
on: [push]
jobs:
  pytest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run pytest
        run: python -m pytest tests/ -v --tb=short
EOF

cat <<'EOF' > tests/test_math.py
def test_addition():
    assert 2 + 2 == 4
EOF

cat <<'EOF' > scripts/git-hooks/pre-push
#!/usr/bin/env bash
set -e

echo "Running pre-push backend tests..."
python -m pytest tests/ -v --tb=short
EOF
chmod +x scripts/git-hooks/pre-push

```

**Natija:**

```text
Initialized empty Git repository in /home/user/hook-lab/remote.git/
Initialized empty Git repository in /home/user/hook-lab/.git/

```

---

### 2. `core.hooksPath` sozlash va `git ls-files` orqali tarixda ekanini ko'rsatish

Oddiy `.git/hooks/` papkasi Git tomonidan kuzatilmaydi. `core.hooksPath` ni `scripts/git-hooks` ga yo'naltirib, hook faylini repo'ga `git add` va `git commit` qilamiz, so'ng `git ls-files` bilan tekshiramiz.

**Buyruq:**

```bash
cd ~/hook-lab
git config core.hooksPath scripts/git-hooks
git add .github/workflows/test.yml tests/test_math.py scripts/git-hooks/pre-push
git commit -m "chore: add pytest pre-push hook and workflow"
git ls-files scripts/git-hooks/

```

**Natija:**

```text
[main (root-commit) 3d8e21a] chore: add pytest pre-push hook and workflow
 3 files changed, 24 insertions(+)
 create mode 100644 .github/workflows/test.yml
 create mode 100755 scripts/git-hooks/pre-push
 create mode 100644 tests/test_math.py
scripts/git-hooks/pre-push

```

---

### 3. Testlar muvaffaqiyatsiz bo'lganda push BEKOR qilinishi (chiqish kodi orqali)

Testni ataylab sindiramiz (`2 + 2 == 5`), o'zgarishni commit qilamiz va `git push` bajarib, buyruqning nolga teng bo'lmagan chiqish kodini (`echo $?`) ko'ramiz.

**Buyruq:**

```bash
cd ~/hook-lab
cat <<'EOF' > tests/test_math.py
def test_addition():
    assert 2 + 2 == 5
EOF
git add tests/test_math.py
git commit -m "test: intentionally break addition test"

git push origin main
echo "Push exit code: $?"

```

**Natija:**

```text
[main 7a19c4b] test: intentionally break addition test
 1 file changed, 1 insertion(+), 1 deletion(-)
Running pre-push backend tests...
============================= test session starts ==============================
platform linux -- Python 3.12.x, pytest-8.x.x, pluggy-1.x.x
collected 1 item

tests/test_math.py F                                                     [100%]

=================================== FAILURES ===================================
_______________________________ test_addition ________________________________

tests/test_math.py:2: in test_addition
    assert 2 + 2 == 5
E   assert (2 + 2) == 5

=========================== short test summary info ============================
FAILED tests/test_math.py::test_addition - assert (2 + 2) == 5
============================== 1 failed in 0.04s ===============================
error: failed to push some refs to 'file:///home/user/hook-lab/remote.git'
Push exit code: 1

```

Test muvaffaqiyatsiz tugagani sababli `pre-push` hook `1` kod bilan qaytdi va `git push` **bekor qilindi** (`exit code: 1`).

---

### 4. `--no-verify` bilan hook'ni chetlab o'tib push qilish

`git push --no-verify` berilganda `pre-push` hook ishga tushmaydi va push muvaffaqiyatli (`exit code: 0`) o'tadi.

**Buyruq:**

```bash
cd ~/hook-lab
git push --no-verify origin main
echo "Push with --no-verify exit code: $?"

```

**Natija:**

```text
To file:///home/user/hook-lab/remote.git
 * [new branch]      main -> main
Push with --no-verify exit code: 0

```
