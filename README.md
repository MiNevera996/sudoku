# Sudoku sin anuncios

App Android (Capacitor) del Sudoku: niveles que se desbloquean, tableros que no se repiten, notas, pistas y tutorial de técnicas. Funciona sin internet.

- `www/index.html` → toda la app (un solo archivo)
- `android/` → proyecto Android
- `.github/workflows/build.yml` → compila el APK firmado y lo publica en *Releases* en cada push a `main`

## Montarlo desde Termux (una sola vez)

Usa la misma clave que la app de stickers (`~/stickers.jks`), así no tienes que crear otra.

```bash
cd ~
cp ~/storage/downloads/sudoku-app.zip .
unzip sudoku-app.zip
cd sudoku-app

git init -b main
git add .
git commit -m "Sudoku v1"
gh repo create sudoku --public --source=. --push

gh secret set KEYSTORE_BASE64 --body "$(base64 -w0 ~/stickers.jks)"
gh secret set KEY_ALIAS --body "stickers"
gh secret set KEYSTORE_PASSWORD
gh secret set KEY_PASSWORD
gh secret list

gh workflow run "Build APK"
sleep 5
gh run watch
```

Las dos contraseñas son las de `stickers.jks`. El build que lanza el `push` fallará porque aún no hay secrets. Es normal: el que cuenta es el de `gh workflow run`.

## Instalar

1. Si instalaste `sudoku-PRUEBA.apk`, desinstálala antes, porque va firmada con otra clave.
2. Abre `https://github.com/MiNevera996/sudoku/releases/latest`, descarga el `.apk` e instálalo.
3. Cada `git push` genera una versión nueva (v1.0.2, v1.0.3…) que se instala encima sin perder el progreso.

## Cambiar la app

Edita `www/index.html`, haz commit y push. No hay paso de compilación de la web.

Para probarla en el navegador: `npm ci && npm run serve` y abre `http://localhost:8080`.

## Si falla el build

```bash
gh run view --log-failed | tail -40
```
