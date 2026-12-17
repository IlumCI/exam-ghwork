# Task 2 – Your own repo from the template

From the PDF: create your repo from `dkoncius/oras-sablonas`, clone it, run the
test, fix the bug in `oras.sh`, commit, push to `main`.

## Step by step

1. Open `github.com/dkoncius/oras-sablonas` → **Use this template** → **Create a new repository**.
   - Name: `oras-kartojimas`
   - Visibility: **Public**
2. Clone it into the `DevOps` folder:

   ```bash
   cd DevOps
   gh repo clone YOURNAME/oras-kartojimas     # or: git clone https://github.com/YOURNAME/oras-kartojimas.git
   cd oras-kartojimas
   git remote -v
   ```

   Expected: **only `origin`**, pointing at `YOURNAME/oras-kartojimas`.

3. Run the test:

   ```bash
   cd failai
   ./oras-testas.sh
   ```

   Expected now: one ❌, `Pavyko: 2 iš 3`, exit code 1.

4. Understand the bug. `README.md` says:

   > žemiau 0 – Šalta; nuo 0 iki 15 imtinai – Vėsu; daugiau nei 15 – Šilta

   *below 0* = Šalta, but `oras.sh` has:

   ```bash
   if [[ $1 -le 0 ]]; then
     echo "Šalta"
   ```

   `-le 0` includes `0`, so `0 °C` prints `Šalta` while the test (and README)
   expect `Vėsu`.

5. Fix it:

   ```bash
   if [[ $1 -lt 0 ]]; then
   ```

6. Re-run: `./oras-testas.sh` → `Pavyko: 3 iš 3`, exit code 0.

7. Commit and push directly to main:

   ```bash
   cd ..
   git add failai/oras.sh
   git commit -m "Fix cold boundary: 0 °C is Vėsu"
   git push
   ```

8. Check the CI run:

   ```bash
   gh run list
   ```

   The top run for your push must be successful (green ✓).

## Checkpoints from the PDF

- `git remote -v` → only `origin` with your name.
- test → `Pavyko: 3 iš 3`.
- `gh run list` → successful run at the top.

## Why push to main works here

After cloning, your local `main` tracks `origin/main`, so plain `git push` is enough
(no `-u` needed – see `../02-git-and-gh/05-branches-and-upstream.md`).
