# WoW Project Ascension (Conquest of Azeroth) en Linux — Guía completa de instalación

**Paso a paso, error por error.** Este es el camino exacto que seguí para
tener el launcher de Ascension corriendo en Linux, incluyendo cada error que
me salió y su solución exacta. Si seguís esto en orden, terminás en la
pantalla de login listo para jugar.

> 🇬🇧 English speaker? Read the [English version](README.md).

## Mi sistema (para que sepas si esto aplica a vos)

| Componente | Valor |
|---|---|
| SO | **CachyOS** (Linux basado en Arch) — esta guía es **solo para Linux**, no Windows |
| Kernel | 7.0.x (cachyos) |
| Escritorio | Hyprland (Wayland) |
| GPU | NVIDIA GTX 1660 Super, driver 610.43.02 |
| RAM | 32 GB |
| Wine (sistema) | wine-11.11 (Staging) — **importante más adelante** |
| Lutris | 0.5.22 (**Flatpak**) |
| Ascension Launcher | 1.0.102 |

Las fechas importan: esto se hizo en **julio de 2026**. Las versiones y los
errores pueden cambiar si leés esto mucho después.

El juego es de la era WoW 3.3.5a (motor de 2010), así que casi cualquier GPU
de la última década sirve. Disco: dejá **~25 GB libres** (launcher + juego).

---

## Paso 0 — Cosas que saber antes de empezar

- La propia página de Ascension dice que Linux es **no soportado**:
  <https://ascension.gg/en/download/unix>
- Usá la versión **Flatpak** de Lutris. Varios usuarios (en CachyOS y Debian)
  reportan que el Lutris nativo de la distro falla donde el Flatpak funciona.
- ⚠️ **Notas de seguridad/legales (leé esto):**
  - Blizzard demandó a Project Ascension en **junio de 2026**. El servidor
    funciona hoy, pero puede cerrar en cualquier momento. No inviertas más
    tiempo ni apego del que estés dispuesto a perder.
  - Usá un **correo (alias) y contraseña únicos** para tu cuenta de Ascension.
    Nunca reutilices una contraseña de otro lado.
  - Recomiendo **no gastar dinero** en el servidor mientras la demanda siga.
  - Descargá el launcher **solo** de `ascension.gg` / `api.ascension.gg` /
    el instalador oficial de Lutris. Nada más.

## Paso 1 — Instalar Lutris (Flatpak)

```bash
# Si no tenés flatpak + flathub, configuralos primero (la mayoría de distros lo traen).
flatpak install -y --system flathub net.lutris.Lutris
```

## Paso 2 — Correr el instalador oficial de Ascension

```bash
flatpak run net.lutris.Lutris -i "https://download.ascension-patch.com/scripts/ascension-lutris.yaml?version=4"
```

Lutris abre con el diálogo "Instalar Ascension WoW":

1. Clic en **Instalar**.
2. Dejá la carpeta por defecto (ej. `~/Games/ascension-wow`). Opcional: marcá
   "Crear acceso directo en el menú de aplicaciones". Clic en **Continuar**.
3. Lutris descarga el runner de Wine (**wine-ge-8-26**, ~220 MB) del GitHub
   oficial de GloriousEggroll. Esperá.
4. Aparece una pantalla de revisión ("latest-v2 en api.ascension.gg"). Clic en
   **Instalar** de nuevo.

Y ahora empiezan los errores. 🙂

## ❌ Error 1: `Install umu to use Proton`

**Cuándo:** justo después de "All files available", antes de crear el prefijo.

**Por qué:** el YAML de Ascension no fija versión de Wine, así que Lutris usa
su default (un build GE-Proton) que necesita `umu` — y el Flatpak de Lutris
no trae `umu`.

**Solución:** decirle a Lutris que use como default el wine-ge que *ya
descargó*. Cerrá Lutris y ejecutá:

```bash
mkdir -p ~/.var/app/net.lutris.Lutris/config/lutris/runners
printf 'wine:\n  version: wine-ge-8-26-x86_64\n' > ~/.var/app/net.lutris.Lutris/config/lutris/runners/wine.yml
```

> Verificá primero el nombre exacto del runner con:
> `ls ~/.var/app/net.lutris.Lutris/data/lutris/runners/wine/`

Volvé a correr el comando del Paso 2 y repetí los mismos clics.

## ❌ Error 2: `The 'DXVK' runtime component is not installed`

**Cuándo:** en el reintento, cuando el instalador configura el juego.

**Por qué:** un Lutris Flatpak recién instalado todavía no descargó sus
componentes de runtime (DXVK, VKD3D, …).

**Solución (GUI, la fácil):** abrí Lutris normal → **Preferencias → pestaña
Actualizaciones** → instalá/actualizá el runtime y DXVK. Después repetí el
instalador.

**Solución (terminal, la que usé yo):**

```bash
flatpak run --cwd=/app/bin --command=python3 net.lutris.Lutris -c "
import gi; gi.require_version('Gtk', '3.0')
from lutris.util.wine.dxvk import DXVKManager
from lutris.util.wine.vkd3d import VKD3DManager
from lutris.util.wine.dxvk_nvapi import DXVKNVAPIManager
from lutris.util.wine.d3d_extras import D3DExtrasManager
for name, cls in {'dxvk': DXVKManager, 'vkd3d': VKD3DManager,
                  'dxvk_nvapi': DXVKNVAPIManager, 'd3d_extras': D3DExtrasManager}.items():
    m = cls(); m.fetch_versions(); m.download(); print(name, 'OK ->', m.version)
"
```

Corré el comando del Paso 2 una vez más. Esta vez sí avanza:

- Crea el prefijo de Wine.
- Corre winetricks **en silencio**: `win10 corefonts dotnet48 vcrun2015`.
  **dotnet48 tarda 10–15 minutos sin progreso visible. NO lo canceles.**
- Aparece el asistente del **Ascension Launcher Setup** (ventana estilo
  Windows): dejá la ruta por defecto `C:\Program Files\Ascension Launcher`,
  Siguiente hasta el final, **desmarcá "Ejecutar Ascension Launcher"**, y
  Terminar.
- Lutris muestra **"¡Instalación completada!"** 🎉 …pero no celebres todavía.

## ❌ Error 3: El launcher "corre" pero nunca aparece la ventana

**Cuándo:** al darle Jugar en Lutris. El juego "arranca" y se detiene al
instante (log de Lutris: `Initial process has exited (return code: 768)` y
`The game has run for a very short time, did it crash?`).

**Por qué (dos problemas apilados):**

1. El Ascension Launcher es una app **Electron** moderna. Bajo wine-ge-8
   falla con `DCompositionCreateDevice3 failed: No implementado (0x80004001)`
   y el proceso GPU de Electron muere en bucle → sin ventana, volcados en
   `AppData/Roaming/projectascension/Crashpad/`. Electron necesita
   DirectComposition, que los Wine 8 viejos no implementan — **Wine ≥ 11 sí**.
2. El launcher trae un `divxtac.dll` que crashea bajo Wine. El script
   comunitario actual de Lutris lo desactiva por registro.

**Solución:** correr el launcher con tu **Wine 11+ del sistema** en vez del
wine-ge de Lutris, y desactivar `divxtac`:

```bash
# 1. Wine del sistema + wine-mono (Arch/CachyOS; usá el equivalente de tu distro)
sudo pacman -S --needed wine wine-mono

# 2. Desactivar la DLL problemática en el prefijo del juego
export WINEPREFIX=~/Games/ascension-wow
wine reg add 'HKCU\Software\Wine\DllOverrides' /v divxtac /t REG_SZ /d disabled /f

# 3. Actualizar el prefijo a tu Wine del sistema (puede tardar unos minutos)
wineboot -u
```

Si en el camino te sale un popup de Wine **"This application could not be
started. Do you want to view information about this issue?"** — es el prefijo
con un registro de mono viejo/desfasado del runner anterior. Instalá el
paquete `wine-mono` de tu distro (paso 1 de arriba), clic en **No** en los
diálogos, y corré `wineboot -u` de nuevo. Después deja de aparecer.

## ❌ Error 4: El **launcher** abre, pero al presionar Jugar no pasa nada (el juego nunca arranca)

**Cuándo:** el launcher funciona y estás logueado, presionás **Jugar** y…
nada. Sin ventana del juego. El proceso del juego muere al instante.

**Por qué (el importante):** el prefijo de Lutris lo **creó wine-ge-8**, pero
ahora lo corrés con **Wine 11 del sistema** (del Error 3, necesario para el
launcher Electron). El launcher es **64-bit** así que sus DLLs se
actualizaron, pero el **juego (`Ascension.exe`) es 32-bit**, y el set de DLLs
de 32-bit (`syswow64`) sigue siendo el de wine-ge-8 — una mezcla rota. Mirá el
log y vas a ver la cadena:

```
err:module:import_dll Library coml2.dll (needed by ole32.dll) not found
err:module:import_dll Library ole32.dll (needed by DINPUT8.dll) not found
err:module:import_dll Library DINPUT8.dll (needed by ...\Ascension.exe) not found
err:module:loader_init Importing dlls for ...\Ascension.exe failed, status c0000135
```

Un `wineboot -u` normal **no** lo arregla: el popup "This application could not
be started" corta el pase de 32-bit (ese helper también es 32-bit — el huevo y
la gallina). Compará las fechas y vas a ver que `system32` (64-bit) está fresco
pero `syswow64` (32-bit) quedó viejo:

```bash
ls -la ~/Games/ascension-wow/drive_c/windows/system32/coml2.dll   # existe, reciente
ls -la ~/Games/ascension-wow/drive_c/windows/syswow64/coml2.dll   # FALTA
```

**Solución — recrear el prefijo con Wine 11 conservando los ~40 GB** (un `mv`
en el mismo disco es instantáneo, no se re-descarga nada):

```bash
export WINEPREFIX=~/Games/ascension-wow
wineserver -k                                   # detener todo lo que use el prefijo

# 1. Mover el prefijo viejo a un lado y crear uno limpio con Wine 11 del sistema
mv ~/Games/ascension-wow ~/Games/ascension-wow.old
WINEPREFIX=~/Games/ascension-wow wineboot -u    # esperá a que termine del todo

# 2. Mover el launcher + toda la descarga del juego al prefijo nuevo (instantáneo)
OLD=~/Games/ascension-wow.old/drive_c
NEW=~/Games/ascension-wow/drive_c
mv "$OLD/Program Files/Ascension Launcher" "$NEW/Program Files/"
mkdir -p "$NEW/users/$USER/AppData/Roaming"
mv "$OLD/users/"*/AppData/Roaming/projectascension \
   "$NEW/users/$USER/AppData/Roaming/" 2>/dev/null   # conserva tu login

# 3. Re-aplicar el override de divxtac en el prefijo nuevo
WINEPREFIX=~/Games/ascension-wow \
  wine reg add 'HKCU\Software\Wine\DllOverrides' /v divxtac /t REG_SZ /d disabled /f
```

Verificá que el fix quedó — `coml2.dll` ahora debe existir en el lado de 32-bit:

```bash
ls -la ~/Games/ascension-wow/drive_c/windows/syswow64/coml2.dll   # ahora presente ✅
```

Lanzá el launcher de nuevo (script del Paso 3 abajo). Va a decir **"Instalación
existente detectada"** apuntando a tu carpeta `.../resources/ascension-live` —
clic en **Continuar → Revincular**. Re-verifica los 40 GB (unos minutos, sin
re-descargar) y ahí sí **Jugar** arranca el juego. Cuando confirmes que
funciona, borrá lo que sobró: `rm -rf ~/Games/ascension-wow.old`.

> Causa raíz en una línea: **un prefijo, dos versiones de Wine = DLLs de 32-bit
> rotas.** Reconstruir el prefijo con un solo Wine (11) deja el lado de 32-bit
> y el de 64-bit consistentes de nuevo.

## Paso 3 — Un script de lanzamiento que siempre funciona

Guardá esto como `~/Games/ascension-wow/jugar-ascension.sh`:

```bash
#!/bin/bash
# Ascension WoW — lanzar con Wine 11+ del sistema (el launcher Electron necesita DirectComposition)
export WINEPREFIX="$HOME/Games/ascension-wow"
export ELECTRON_DISABLE_SANDBOX=1
export WINEDEBUG=-all
cd "$WINEPREFIX/drive_c/Program Files/Ascension Launcher" || exit 1
exec wine "Ascension Launcher.exe" "$@"
```

```bash
chmod +x ~/Games/ascension-wow/jugar-ascension.sh
~/Games/ascension-wow/jugar-ascension.sh
```

Entrada de menú opcional — guardala como
`~/.local/share/applications/ascension-wow.desktop`
(y borrá la rota que generó Lutris, `net.lutris.ascension-wow-1.desktop`):

```ini
[Desktop Entry]
Type=Application
Name=Ascension WoW (Conquest of Azeroth)
Exec=/home/TUUSUARIO/Games/ascension-wow/jugar-ascension.sh
Path=/home/TUUSUARIO/Games/ascension-wow
Icon=wine
Categories=Game;
Terminal=false
```

## Paso 4 — Jugar

El launcher abre en **"Inicia sesión en tu cuenta de Ascension"**. Creá tu
cuenta (abre el navegador — recordá: **contraseña única**), iniciá sesión,
elegí el reino de **Conquest of Azeroth** y dejá que el launcher descargue el
juego (~15–20 GB). Listo — 21 clases custom en Linux. 🐧⚔️

## Referencia rápida de errores

| Error (textual) | Solución |
|---|---|
| `Install umu to use Proton` | Fijar wine-ge como default de Lutris → Error 1 |
| `The 'DXVK' runtime component is not installed` | Descargar componentes de runtime → Error 2 |
| El juego sale al instante, `return code: 768`, sin ventana | Electron vs Wine viejo → Error 3 (Wine 11+ del sistema) |
| `DCompositionCreateDevice3 failed ... (0x80004001)` en los logs | Lo mismo → Error 3 |
| El launcher abre pero **Jugar** no hace nada / el juego nunca arranca | DLLs de 32-bit incompatibles → Error 4 (recrear prefijo con Wine 11) |
| `coml2.dll ... not found` / `Ascension.exe ... status c0000135` en el log | Lo mismo → Error 4 |
| Popup `This application could not be started.` | Instalar `wine-mono` de la distro, clic en No, `wineboot -u` |
| dotnet48 parece congelado 10+ min | No está congelado. Esperá. |

## Notas

- Todo se descarga solo de fuentes oficiales: `ascension.gg`,
  `api.ascension.gg`, `download.ascension-patch.com`, `dl.winehq.org` y los
  releases de GitHub de GloriousEggroll y Lutris.
- Wine **no** es un sandbox. Tratá el prefijo como cualquier app de Windows.
- Esta guía refleja **julio de 2026**. Si Ascension actualiza el launcher o el
  script de Lutris, algunos errores pueden desaparecer (o aparecer nuevos).
  PRs e issues bienvenidos.

*Escrita después de una sesión real de instalación en CachyOS — cada error de
arriba pasó de verdad, en ese orden, y cada solución es la que funcionó.*
