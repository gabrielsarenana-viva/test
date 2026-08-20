# Demo Flask + Railway

Ejemplo mínimo de sitio web (con página visual, no solo JSON) en Flask, listo para desplegarse en Railway.

## 1. Probar localmente

```bash
pip install -r requirements.txt
python app.py
```

Abre http://localhost:5000

## 2. Subir a GitHub

```bash
git init
git add .
git commit -m "Primer commit: demo Flask"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

(Antes crea el repo vacío en GitHub, o usa `gh repo create TU_REPO --public --source=. --push` si tienes la CLI de GitHub instalada).

## 3. Desplegar en Railway

**Opción A — Desde la web (más fácil):**
1. Entra a https://railway.app y da clic en "New Project".
2. Elige "Deploy from GitHub repo" y selecciona tu repositorio.
3. Railway detecta automáticamente que es Python y usa el `Procfile` para correr `gunicorn app:app`.
4. Railway asigna la variable `PORT` sola — el script ya la lee, así que no necesitas configurar nada extra.
5. En unos segundos te da una URL pública tipo `https://tu-app.up.railway.app`.

**Opción B — Con Railway CLI:**
```bash
npm install -g @railway/cli
railway login
railway init
railway up
```

## Notas
- `Procfile` le dice a Railway cómo arrancar la app en producción (con `gunicorn`, más robusto que el servidor de desarrollo de Flask).
- Cada vez que hagas `git push` a `main`, Railway puede redeployar automáticamente si conectaste el repo (deploy continuo).
