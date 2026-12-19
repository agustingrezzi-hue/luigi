# Vamos Luigi — guía para Claude Code

Agus (Luján, Buenos Aires) lleva **Vamos Luigi**, prepizzas y focaccias artesanales, con su compañera Agos. Esto es la app de gestión que usan los dos desde el celular. **Este archivo va en la raíz del repo `luigi`.**

## Cómo trabajar con Agus

- Español rioplatense, directo, sin disclaimers. Si algo está mal planteado, decírselo.
- Cambio chico: hacerlo y contar en pocas líneas qué cambió.
- Cambio grande, caro de rehacer o que dependa de una decisión suya: primero una devolución corta (qué proponés, qué tiene que decidir) y después implementar.
- **Nunca dar por hecho código sin probarlo.** Se corren las pruebas que tocan y se agrega una nueva por cada cosa que se suma.
- No explicar el funcionamiento interno salvo que lo pida. Usa el sistema desde el celular, con poco tiempo y las manos en la masa: pocos toques, números grandes, nada de textos largos en pantalla.
- **Los datos de la planilla son reales (producción).** No se borran ni se reescriben a mano sin avisarle antes. Los cambios de datos van como migración (ver abajo).
- No quiere depender de Claude para que el sistema ande: la app funciona sola. Claude es para construirla y analizar datos.

## El sistema: dos piezas que se actualizan por separado

| pieza | dónde | qué es |
|---|---|---|
| **La app** | este repo, servido por GitHub Pages: https://agustingrezzi-hue.github.io/luigi/ | `index.html` ES el panel. Se instala como app en los dos celulares. |
| **El servidor** | Apps Script dentro de la planilla "Vamos Luigi — base" (`1YJYBdn6v4I3OPqCxrnZDjs--BbKThqjmwCgp0Q3RvVs`) | Solo guarda y lee. No calcula nada. **Toda la lógica vive en el panel.** |

- Datos: hojas `db_*` de esa planilla.
- URL del servidor (`/exec`): `https://script.google.com/macros/s/AKfycbzT2Kj19u7R72287obeTdvr2Zf3MPkWBG1YckWb1fihL7ulU5mpDGkemJHugaezAd4Z/exec`. **El id de la implementación es la parte `AKfycbzT2…` de esa URL. No puede cambiar nunca**: si cambia, la app deja de hablar con el servidor.
- Si un cambio necesita el servidor nuevo, **hay que decírselo a Agus al terminar** y desplegar las dos piezas juntas (primero el servidor, después la app).

## En la PC de Agus (Windows)

- El repo clonado está en `D:\G R E\AA_V A M O S  L U I G I\2.0\APP\luigi`. Las carpetas viejas de al lado (`APP\fuente`, `2.0\fuente`, `index_2.html`) son copias anteriores: no se trabaja ahí.
- Es `python` (no `python3`). Node 24.
- Playwright está instalado en la raíz del repo (`node_modules/`, ignorado por git). Si falta: `npm install playwright` y `npx playwright install chromium`.
- `armar.py` y `preparar_pruebas.py` usan su propia carpeta como raíz (antes apuntaban a `/home/claude/vl/`).
- Las pruebas que piden cosas a internet (el clima de open-meteo) van con respuesta fija (`pg.route`): acá sí hay red y si no se fija, tardan y fallan.

## Estructura del repo

```
index.html              ← la app publicada (resultado de armar.py; NO se edita a mano)
sw.js, manifest.webmanifest, icono-*.png   ← junto a index.html
fuente/
  panel_src.html        ← FUENTE DEL PANEL. Todo se edita acá.
  armar.py              ← produce paginita/index.html, panel2.html, VL_PANEL.txt
  VL_API2.gs            ← el servidor (va a Apps Script como Código.gs)
  VL_DATOS.gs           ← semilla real (170 docs), la usa test_api2.js
  preparar_pruebas.py, httpmock.js, servidorcito.js, _seed.js, test_*.js
  logo.png, logo_azul.png, LEEME.md
  paginita/             ← salida de armar.py: index.html + sw.js + manifest + íconos
```

> Si el repo está desordenado respecto de esto, no reorganizar sin preguntar. Primero mirar qué hay (`git ls-files`) y proponer.

## Flujo de un cambio

```bash
cd fuente
python armar.py               # arma la app. Frena con "FALTA(N)" si falta un archivo
python preparar_pruebas.py    # arma las copias de prueba con el servidor falso
node test_nuevos.js           # cada prueba POR SEPARADO (juntas pasan los timeouts)
```

1. Editar `fuente/panel_src.html` (y `VL_API2.gs` si toca el servidor).
2. `armar.py`.
3. Correr las pruebas que tocan. Mínimo: `test_nuevos`, `test_arranque`, `test_apps`. Según lo que se toque: `test_entregas`, `test_kilos`, `test_amasado`, `test_sinpost`, `test_trabado`, `test_api2` (servidor), `test_sw` (service worker).
4. Agregar una prueba nueva (en `test_nuevos.js`) por cada cosa que se suma. Ver la captura si es visual (Playwright).
5. Desplegar (abajo).

`test2.js` y `test3.js` necesitan `mockdb.js` (no está en el repo): se saltean solas. Es normal.

## Desplegar la app (GitHub)

`paginita/index.html` → **`index.html` en la raíz del repo**. Si cambiaron `sw.js`, `manifest` o íconos, también.

```bash
cp fuente/paginita/index.html index.html
git add -A && git commit -m "…" && git push origin main
```

GitHub Pages publica solo. La app instalada muestra el cartel "Hay una versión nueva del panel · Actualizar" en la primera apertura, o al volver a la app desde segundo plano (desde el 19/12; el teléfono no recarga la app al retomarla, así que antes nunca se enteraba). Las versiones anteriores a esa necesitan cerrar la app del todo y abrirla dos veces.

Verificar después: abrir https://agustingrezzi-hue.github.io/luigi/ (esperar ~1 min) y comprobar que la versión nueva está.

## Desplegar el servidor (Apps Script con clasp)

Instalación única: Node 22+, `npm install -g @google/clasp`, `clasp login`, y activar la **Google Apps Script API** en https://script.google.com/home/usersettings. El `scriptId` está en Apps Script → Configuración del proyecto → ID de la secuencia de comandos (pedírselo a Agus una vez; guardarlo en `.clasp.json`, que no se sube al repo).

Carpeta de despliegue aparte (ej. `servidor/`) con `.clasp.json` (`{"scriptId":"…","rootDir":"."}`), `appsscript.json` y **un único archivo de código**: `VL_API2.gs` copiado como `Código.gs` (en clasp, `Código.js`/`Código.gs` según `scriptExtensions`; verificar que en el proyecto quede como `Código.gs`).

**Primera vez, antes de empujar nada:** `clasp pull` a una carpeta temporal y mirar qué hay en el proyecto de verdad. El `clasp push` **reemplaza todo el contenido remoto**: lo que no esté local se borra (ej. el `panel.html` viejo, que ya no se usa, pero preguntar antes de borrarlo). Mostrarle a Agus la lista de archivos antes del primer push.

Cada despliegue:

```bash
cp ../fuente/VL_API2.gs Código.gs
clasp push
clasp create-version "descripción del cambio"        # anotar el número de versión
clasp update-deployment AKfycbzT2Kj19u7R72287obeTdvr2Zf3MPkWBG1YckWb1fihL7ulU5mpDGkemJHugaezAd4Z -V <versión> -d "descripción"
```

(En clasp v2 era `clasp redeploy <id> <versión> <desc>`. Probar `clasp update-deployment --help` si el flag no responde.)

Verificar siempre: abrir `<URL>/exec?r=todo` y comprobar que devuelve todas las colecciones (`productos, insumos, clientes, tandas, pedidos, movimientos, recetas, config, notas, finanzas`). Y que la URL `/exec` sigue siendo la misma.

**Reglas que ya costaron caro:**
- **Un solo archivo de código: `Código.gs`.** Un segundo `.gs` define las mismas funciones y, como carga último, pisa al primero: el servidor se porta como el viejo.
- **Nunca crear una implementación nueva** (`create-deployment` / "Nueva implementación"): cambia la URL y rompe la app instalada. Siempre `update-deployment` sobre el id de arriba.
- Si el servidor no se porta como el código que ves: mirar la lista de archivos del proyecto antes que nada.

## Reglas técnicas

- **Google Sheets adivina los tipos**: devuelve fechas como `Date` y los sí/no como las palabras `"true"`/`"false"`. Nunca confiar en que la planilla devuelve lo que se le dio. Las hojas se marcan formato texto y `desArmar_` restaura fechas, sí/no y números.
- **Service worker** (`sw.js`, caché `luigi-N`): la bajada de la versión nueva tiene que ir dentro de `event.waitUntil(...)`. Sin eso la app instalada se queda clavada en la vieja y ni reinstalar lo arregla. Si se cambia `sw.js`, subir el número de la caché. `armar.py` inyecta `window.__VL_VER` (hash) para el aviso de versión nueva.
- **Migraciones**: se corren una sola vez, son idempotentes y quedan anotadas en `config/migraciones` (ej. `preciosDic26`). Para tocar datos reales de la planilla: migración dentro del panel, no escritura a mano.
- Los pedidos guardan el **precio congelado** en cada línea: cambiar el precio de un producto no toca pedidos ya cargados.
- El panel manda cambios en **lotes** con cola optimista en el teléfono (`compactarCola()`, apartados `vl_apartados`). El servidor aplica cada cambio por su cuenta y devuelve `rechazadas`. No reintroducir "cortar en el primero que falla".
- El logo del `src` ya trae `data:image/png;base64,`: `armar.py` reemplaza `__LOGO__` solo con base64 pelado.
- `marca` ya es la clase de la barra negra de la cabecera: no reusar.
- El proxy/entorno de Claude Code puede no llegar a `script.google.com`: si no hay red, decirlo y entregar los archivos listos en vez de insistir.

## Cómo hablamos del negocio

- **Tanda** = una semana (el lunes es su id). Adentro hay 1, 2 o 3 **entregas**; cada entrega es un amasado propio (tanda 01, 02, 03). Las semanas se nombran "03 SEP" (qué lunes del mes y el mes).
- **Heladera** se mide en **bandejas**: 6 prepizzas, 3 focaccias medianas o 1 grande por bandeja, sin mezclar tipos.
- **Biga**: parte de la harina se adelanta el día antes; se activa por masa en cada entrega. **Masa única**: una sola receta para todo, bollando cada tamaño aparte.
- **Laboratorio**: cada amasado guarda temperaturas, tiempos, clima y la fermentación de los bollos (heladera, salida, horno, controles intermedios).
- La tirada de amasado **no tiene tope** de kilos (se quitó `maxAmasadora`).
- Precios de venta (dic 2026): prepizza $5.000 (2 × $10.000), focaccia mediana $8.000, grande $18.000. Se editan desde Recetas → "Precios de venta".
- Ritmo: 1–2 entregas por semana. Meta: ~100 prepizzas semanales en varias tandas.

## Más contexto

El detalle (modelo de datos, recetas y costos, decisiones comerciales, errores ya resueltos) está en el proyecto de Claude "Vamos Luigi" de Agus: `la-app.md`, `panel-y-modelo-de-datos.md`, `recetas-y-stock.md`, `sistema-administrativo.md`, `api-contrato.md`. Si están copiados en `docs/` del repo, leer el que corresponda **antes de tocar esa parte**. Cuando algo quede resuelto y sirva para más adelante, actualizar el doc que corresponda en vez de dejarlo solo en el chat.

## Pendientes conocidos

- Cargar precios de "Bolsa polipropileno 25x30" y "Bandeja aluminio F-100" (el costo de la focaccia mediana está bajo hasta entonces).
- Confirmar con Agus si el cliente `unlu` quedó con el nombre "Feria NoDo" a propósito.
- Hacer que `/exec` sin parámetros redirija a la app.
- Reconstruir `mockdb.js` si se quieren volver a correr `test2.js`/`test3.js`.
