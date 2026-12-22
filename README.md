# Mini Doom

Un clon de Doom para celular y PC, hecho con Three.js. Todo el juego vive en un único archivo (`index.html`, versión actual `v95`): modelos 3D, texturas, música y efectos de sonido van incluidos, así que funciona sin conexión (salvo las cuentas y la clasificatoria).

Cada actualización suma `+1` a la versión (`v95`, `v96`, …); en `package.json` y `electron/package.json` se refleja como `0.95.0` por el requisito `X.Y.Z` de npm y Electron.

Proyecto personal, sin fines comerciales.

## Jugar

| Plataforma | Cómo |
|---|---|
| **Navegador** (sin instalar nada) | https://pedroprdh.github.io/mini-doom/ — también se puede "Instalar app" desde Chrome |
| **Android** | Pestaña **Actions** → "Construir APK" → última ejecución → artefacto **MiniDoom-apk** (`app-debug.apk`). Hay que permitir "instalar apps desconocidas" |
| **Windows** | [Releases → pc-latest](../../releases/tag/pc-latest) → `MiniDoom-PC.exe` (portable, sin instalación). Windows puede mostrar el aviso de SmartScreen porque no está firmado: "Más información → Ejecutar de todas formas" |

Cada push a `main` regenera automáticamente la web, el APK y el `.exe`.

## Contenido

- **18 niveles** en 3 actos:
  - **Infierno (1–6):** cierra con el jefe **Icono del Pecado** (nivel 6).
  - **Tierra y Núcleo (7–13):** calles, parque, autopista, azotea, subestación, el jefe **El Dínamo** (nivel 12) y plataforma de lanzamiento (nivel 13).
  - **Luna (14–18):** baja gravedad, oxígeno limitado con tubos en el escenario, zonas oscuras con linterna (niveles 16–17) y jefe final **La Reina del Vacío** (nivel 18: *El Nido*).
- **34 entradas de enemigos** (incluidos variantes lunares y los 3 jefes), con IA por mapa de flujo, esquive y alerta en grupo.
- **10 armas**: pistola, escopeta, ametralladora (*metralla*), plasma (con aturdimiento), superescopeta, lanzacohetes, BFG, **motosierra** (corte continuo cuerpo a cuerpo; suelta vida, munición o armadura con más frecuencia), **Mata-Dínamos** (explosión y parálisis) y **Cañón de Riel**.
- **Equipo especial**:
  - **Botas** (se desbloquean al vencer al Icono del Pecado): doble salto y deslizamiento / salto por las paredes.
  - **Escudo del Dínamo**: reduce el daño recibido, potencia el dash con embestida paralizante y genera una onda de choque al caer desde altura.
  - **Linterna**: disponible en los niveles oscuros de la Luna (16 y 17).
- **3 cámaras**: primera persona, tercera persona y tercera persona estilo *Gears of War* (hombro, zoom al apuntar y cobertura).
- **Rueda de armas**: mantener ARMA (o `Q`) abre un selector radial con el mundo en cámara lenta (o en pausa, desde Ajustes).
- **Pantalla de carga** con barra de progreso y consejos, **guardado** automático al empezar cada nivel y botón *Continuar*.
- **Modo rejugar**: al terminar el juego se puede elegir cualquier nivel y jugarlo con el equipamiento desbloqueado.
- **Cuentas y clasificatoria**: ingreso con Google (solo en la web) o con correo y contraseña. Ranking global en 8 categorías: monstruos eliminados, juegos completados, victorias contra el Icono del Pecado, El Dínamo, cables, La Reina del Vacío, niveles superados y muertes.

## Controles

**Celular**
- Joystick izquierdo: moverse · deslizar a la derecha: mirar.
- **FUEGO**: disparar; mientras se mantiene, arrastrar el dedo también apunta.
- **ARMA**: tocar = siguiente arma · mantener = rueda de armas (arrastrar hacia el arma y soltar).
- **DASH** y **SALTO** (con las botas).

**PC (mouse y teclado)**
- `WASD` mover · mouse apuntar · clic izquierdo disparar · clic derecho o `X` dash · `Espacio` (o `C`) saltar · `Shift` correr.
- `Q` (mantener) rueda de armas · rueda del mouse o `1`–`9` y `0` cambiar de arma.
- `V` cambiar cámara · `F` linterna (en niveles oscuros) · `Esc` / `P` pausa · `F11` pantalla completa (versión `.exe`).

**Mando** (Xbox / estándar y no estándar)
- Stick izquierdo mover (clic del stick = correr) · stick derecho apuntar · `RT` disparar · `A` saltar · `B` o `LT` dash.
- `RB` / `LB` o cruceta: cambiar de arma · `Y` (mantener) rueda de armas, elegir con el stick derecho · `Start` pausa (incluye panel de diagnóstico del mando).

La interfaz táctil se oculta sola al detectar mouse o mando, y vuelve si se toca la pantalla.

## Ajustes útiles

Dificultad (`Fácil` / `Normal` / `Difícil` / `Pesadilla`), resolución 3D, resolución dinámica, **escalado FSR 1.0 y FSR temporal (beta)**, texturas, luces, partículas, sangre y gore, sacudida de cámara, radar, cámara, campo de visión, sensibilidad, calidad de modelos (sencillos/detallados), música y efectos, **límite de FPS (30 / 60 / 120 / 144 / 180 / sin límite)**, contador de FPS (simple o detallado), cinemáticas y comportamiento de la rueda de armas.

## Cuentas online (Firebase)

Usa Firebase Authentication y Cloud Firestore (plan gratuito). Las reglas de seguridad están en [`firestore.rules`](firestore.rules) y los pasos para montarlo en tu propio proyecto en [`CUENTAS.md`](CUENTAS.md). La configuración web de Firebase está incrustada en el juego (no es secreta: la seguridad la dan las reglas).

Limitaciones conocidas:
- Google no permite su login dentro de apps embebidas, así que en el APK y en el `.exe` el acceso es con correo y contraseña.
- Es un juego del lado del cliente: las reglas limitan cuánto puede subir cada contador por escritura, pero no impiden del todo que alguien falsee estadísticas.

## Estructura del repositorio

```
index.html                  el juego completo (web, APK y PC lo usan)
manifest.webmanifest, sw.js instalación como app (PWA)
electron/                   envoltorio de escritorio (Electron) → .exe portable
android-icons/              iconos adaptables para el APK de Android
src/levels/                 generadores de niveles (Python) y mapas JSON
src/tools/                  utilidades de modelos y niveles de detalle (Python)
.github/workflows/
  main.yml                  construye el APK (Capacitor)
  pc.yml                    construye el .exe (Electron) y lo publica en la release pc-latest
  web.yml                   publica la web en GitHub Pages
firestore.rules             reglas de la base de datos
CUENTAS.md                  guía para configurar Firebase
```

`index.html` es un archivo generado (≈28 MB) a partir del código fuente del juego, los modelos 3D y el audio; por eso los generadores de `src/` están aparte. *(Nota: `src/tools/gd2.py` importa los módulos externos `gd` y `palettes`, que no están incluidos en este repositorio.)*

## Compilar a mano

**APK**: Node 18+, JDK 17 y Android SDK.
```
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
**PC**: dentro de `electron/`, copiar `index.html` a `electron/app/` y `icon-512.png` a `electron/icon.png`, luego `npm install && npx electron-builder --win portable`.

El APK de depuración sirve para uso personal. Para publicar en Google Play hay que firmarlo con una llave propia.
