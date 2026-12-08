# Guía del equipo: cómo trabajar en el repo

Guía rápida para escribir código, hacer cambios y subirlos sin pisarnos.

---

## 0. Una sola vez (al empezar)

1. Acepta la invitación del repo (te llega por email).
2. Descarga el repo en tu ordenador:
   ```powershell
   git clone https://github.com/JaimeMarcosVives/formulai1-pitstop.git
   ```
3. Entra en la carpeta y crea el entorno virtual del proyecto (`.venv`) con las librerías:
   ```powershell
   cd formulai1-pitstop
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
   > El `.venv` es una carpeta con el Python y las librerías **solo de este proyecto**.
   > Cada uno crea el suyo en su ordenador; **no se sube a GitHub** (está en `.gitignore`).
   > Necesitas Python 3.11 o superior (`python --version` para comprobarlo).
4. Abre la carpeta en VS Code: **File → Open Folder** → `formulai1-pitstop`.
5. Elige el kernel del notebook: arriba a la derecha → **Select Kernel** → **Python Environments…** → **`.venv`**.
   > Si no aparece, cierra VS Code y vuelve a abrir la carpeta.
6. Pulsa **Run All** para comprobar que todo funciona.

Si alguien añade una librería nueva a `requirements.txt`, después de hacer `git pull` vuelve a ejecutar:
```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

---

## 1. Dónde va cada cosa

```
formulai1-pitstop/
├── CODE/        ← notebooks y código (aquí trabajamos)
├── DATASET/     ← CSV originales (NO se modifican nunca)
├── README.md
└── requirements.txt
```

- Los notebooks van en `CODE/` y se numeran: `01-DataUnderstanding.ipynb`, `02-DataCleaning.ipynb`, …
- Para leer un CSV desde un notebook de `CODE/`, la ruta es `../DATASET/`:
  ```python
  import pandas as pd
  lap_times = pd.read_csv("../DATASET/lap_times.csv", na_values="\\N")
  ```
  > `na_values="\\N"` es importante: en este dataset los vacíos vienen escritos como `\N`.
- Si generas un dataset limpio, guárdalo en otra carpeta (p. ej. `DATASET/processed/`), nunca sobrescribas los originales.

---

## 2. La rutina de cada día (lo más importante)

Siempre en este orden:

### ① Antes de tocar nada: bajar lo último
```powershell
git pull
```
Así tienes los cambios que hayan subido los demás.

### ② Trabajar
Escribe tu código, ejecuta celdas, prueba cosas… (ver apartado 3).

### ③ Antes de guardar en Git: limpiar el notebook
En el notebook pulsa **Clear All Outputs** (barra de arriba) y luego **Ctrl + S**.
> Así el archivo pesa menos y casi no hay conflictos.

### ④ Guardar el cambio (commit) y subirlo (push)
```powershell
git add .
git commit -m "Añadida sección de valores nulos en pit_stops"
git push
```

**Resumen en una línea:** `pull` → trabajar → *Clear All Outputs* → `add` → `commit` → `push`.

---

## 3. Cómo escribir en el notebook

- **Celda de código** (`+ Code`): para Python. Se ejecuta con **Shift + Enter**.
- **Celda de texto** (`+ Markdown`): para títulos y explicaciones. Usa `#`, `##` para títulos.
- Elige el kernel arriba a la derecha (**Select Kernel** → tu entorno de Python).

### Reglas para no pisarnos en el notebook común
1. **Cada uno trabaja solo en su sección** (están marcadas con su nombre).
2. **No borres ni cambies celdas de otra persona.** Si ves algo mal, díselo por WhatsApp.
3. **Avisa por WhatsApp** antes de editar el notebook común: *"Toco el 01 ahora"*.
4. Si vas a probar muchas cosas, hazlo en **tu propio notebook** (`CODE/pruebas_tunombre.ipynb`) y luego copia al común solo lo que funcione.
5. Explica lo que haces con una celda Markdown antes de cada bloque de código. Esto luego va al informe.

---

## 4. Hacerlo con botones en VS Code (sin terminal)

1. Pulsa el icono de **Source Control** (el de las ramitas, a la izquierda) o **Ctrl + Shift + G**.
2. Verás la lista de archivos que has cambiado.
3. Escribe el mensaje arriba, en la caja *Message*.
4. Pulsa **Commit** (si pregunta "stage all changes?", di **Yes**).
5. Pulsa **Sync Changes** → esto hace `pull` y `push` a la vez.

Para bajar cambios de los demás: los tres puntos `···` del panel → **Pull**.

---

## 5. Buenos mensajes de commit

Cortos y que digan **qué** has hecho:

| ✅ Bien | ❌ Mal |
|---|---|
| `Añadido análisis de nulos en results` | `cambios` |
| `Gráfico de duración de stints por circuito` | `update` |
| `Filtradas carreras anteriores a 2011` | `asdf` |

Haz commits **pequeños y frecuentes** (uno por cada cosa terminada), no uno enorme al final del día.
> Cuentan como tu contribución individual (PI9): que cada uno suba sus cambios desde su propia cuenta.

---

## 6. Problemas típicos y cómo arreglarlos

### "rejected… fetch first" al hacer `push`
Alguien subió algo antes que tú. Solución:
```powershell
git pull
git push
```

### Conflicto (`CONFLICT`) al hacer `pull`
Dos personas tocaron lo mismo. **No te asustes y no borres nada:**
1. Avisa por WhatsApp.
2. Si es un notebook y no sabes arreglarlo, guarda una copia de tu versión con otro nombre, luego:
   ```powershell
   git checkout --theirs CODE/nombre.ipynb
   git add .
   git commit -m "Resuelto conflicto en nombre.ipynb"
   ```
   y vuelve a pegar tus celdas desde la copia.
3. Si tienes dudas, pide ayuda antes de hacer nada más.

### Quiero deshacer cambios que aún no he guardado (commit)
En VS Code, Source Control → clic derecho sobre el archivo → **Discard Changes**.
> ⚠️ Esto borra tus cambios en ese archivo, úsalo con cuidado.

### "requires the ipykernel package" o `ModuleNotFoundError: No module named 'pandas'`
Tienes seleccionado otro Python. Cambia el kernel a **`.venv`** (paso 5 del apartado 0).
No pulses *Install* en otro Python.

### Ver qué he cambiado
```powershell
git status
```

---

## 7. Extra (opcional): trabajar con ramas

Si quieres probar algo grande sin tocar la versión principal:
```powershell
git checkout -b eda-cesar        # crea tu rama y te cambia a ella
# ...trabajas, add, commit...
git push -u origin eda-cesar     # la subes
```
Luego en GitHub pulsa **Compare & pull request** y otro del equipo lo revisa antes de unirlo a `main`.
Para volver a la rama principal: `git checkout main`.

---

## Chuleta

| Quiero… | Comando |
|---|---|
| Bajar lo último | `git pull` |
| Ver qué he cambiado | `git status` |
| Preparar todos los cambios | `git add .` |
| Guardar con mensaje | `git commit -m "mensaje"` |
| Subir a GitHub | `git push` |
