# Comparador de Waltz Jump — Tech PO Case Study (MVP v1.0)

Aplicación web **100% client-side** para analizar, comparar y rankear intentos de **Waltz Jump** en patín artístico sobre ruedas desde el navegador, **sin subir videos a servidores externos**.

> **Autora:** Jesica Nahir Rivadeneira — Tech Product Owner · Project Manager · AI & Data Products  
> **LinkedIn:** [linkedin.com/in/jesica-rivadeneira](https://www.linkedin.com/in/jesica-rivadeneira)

---

## 1. Problema & Oportunidad

En entrenamientos de patín artístico sobre ruedas, revisar la altura y la técnica de un salto con el celular suele depender de apreciación visual o de apps pagas que suben el video a la nube. Eso introduce tres fricciones claras:

1. **Privacidad y menores:** familias y entrenadores evitan subir videos de menores a servidores de terceros.
2. **Falta de referencia objetiva:** sin medir el tiempo de vuelo, comparar dos intentos o evaluar progreso entre semanas es subjetivo.
3. **Asimetría de grabación:** videos grabados desde distintos lados o con entradas muy largas dificultan comparar postura y despegue cuadro a cuadro.

---

## 2. Usuarios & Jobs-to-be-Done (JTBD)

| Segmento | Job-to-be-Done | Resultado esperado |
|---|---|---|
| **Patinador/a** | Medir mi tiempo de vuelo y comparar mis saltos entre prácticas | Ver progreso real en `cm`, `s` y ranking con estrellas |
| **Entrenador/a** | Mostrar despegue, eje y caída en cámara lenta comparada | Superponer dos intentos sincronizados en el despegue |
| **Familia** | Contar con una herramienta simple, gratuita y segura | Analizar y exportar resultados sin crear cuentas ni subir videos |

---

## 3. Alcance del MVP (v1.0)

| Módulo | Capacidades implementadas | Regla / Valor de producto |
|---|---|---|
| **Ingesta & Edición virtual** | Carga drag & drop de 2 videos (`MP4`, `MOV`, `WebM`), nombres editables, **recorte virtual** (`✂ Inicio` / `✂ Fin`), **espejado horizontal** (`Espejar ↔`) | Evita re-encodear video en el navegador y unifica saltos grabados de lados opuestos |
| **Análisis cuadro a cuadro** | Paso `−5`, `−1`, `+1`, `+5`, atajos (`Espacio`, `←/→`, `D`, `A`), barra de ventana de vuelo, detección de FPS | Precisión temporal sin salir de la pestaña |
| **KPIs & Trayectoria** | Altura estimada (`cm`), tiempo de vuelo (`s`), diferencia (`cm` y `%`), **ranking en estrellas** relativo y **curva parabólica SVG** | Inicia en `0 cm` / `0,00 s`; calcula únicamente con marcas reales |
| **Superposición sincronizada** | Reproducción simultánea en `0,25×` alineada al despegue, control de opacidad y pausa/reanudación acotada al salto | Compara postura y eje sin reproducir entradas largas |
| **Planilla de juez (Rollart)** | Checklist técnico orientativo sobre valor base `0,4` (QOE `-3` a `+2`) | Aclara explícitamente que es orientativa y no un puntaje oficial |
| **Tarjeta PNG** | Exportación vertical `1080×1350` con frame actual (espejado si aplica), estrellas y QOE opcional | Lista para compartir o guardar en galería |
| **Historial & Ranking ★** | Persistencia en `localStorage` (máx. 20), notas, KPIs agregados, gráfico de barras SVG, vista **Más recientes \| Ranking ★** (podio `🥇 #1`, `🥈 #2`, `🥉 #3`), borrado individual/total y **exportación CSV** | Misma lógica de estrellas en pantalla y en CSV |
| **Guía de grabación** | Checklist interactivo de 6 puntos con barra de progreso persistida | Reduce errores de medición e incluye consentimiento para menores |

---

## 4. Arquitectura & Decisiones Técnicas (Trade-offs)

### 4.1. Arquitectura *Zero-Backend / Single-File*
- **Decisión:** toda la app vive en un único archivo [`index.html`](./index.html) en HTML/CSS/JS vanilla, sin bundler, sin frameworks y sin llamadas de red externas.
- **Por qué (Tech PO trade-off):** elimina costos de hosting/storage de video, garantiza *privacy by design* por construcción y permite publicar en segundos en GitHub Pages o abrir el archivo en local sin dependencias.

### 4.2. Pipeline de Video & Memoria
- **Carga local:** `URL.createObjectURL(file)` vincula el archivo directamente al `<video>`. Al reemplazar un video, se limpia primero el slot de superposición (`clearOverlaySlot`), se cancelan listeners `seeked` pendientes y luego se ejecuta `URL.revokeObjectURL()` para evitar fugas de memoria.
- **Detección de FPS:** utiliza `requestVideoFrameCallback` recursivo (`trackFrame`) para estimar el delta mínimo entre cuadros mientras el video corre, con fallback seguro a `1/60 s`.
- **Recorte virtual (`trimStart` / `trimEnd`):** limita el rango del slider, los saltos por cuadro y la reproducción sin usar `MediaRecorder` ni `ffmpeg.wasm` (mantiene el bundle liviano y compatible).

### 4.3. Física aplicada & Sincronización
- **Modelo físico:**
  $$h = \frac{g \cdot t^2}{8} \quad (g = 981\ \text{cm/s}^2)$$
  donde $t = t_{\text{aterrizaje}} - t_{\text{despegue}}$.
- **Sincronización de superposición:** calcula un margen simétrico `lead = Math.min(0.5, up1 - trimStart1, up2 - trimStart2)`, sincroniza ambos `<video>` mediante un contador de eventos `seeked` con tokens por elemento (`WeakMap`) y recién entonces inicia `playbackRate = 0.25`. Se detiene automáticamente `0,4 s` después del aterrizaje (o al fin del recorte).
- **Espejado consistente:** aplica `transform: scaleX(-1)` en el reproductor y en la superposición, y replica la inversión con `ctx.translate(w, 0); ctx.scale(-1, 1)` al capturar miniaturas o generar la tarjeta PNG.

### 4.4. Accesibilidad & UI
- Tabs con `role="tablist"`, `role="tab"`, `aria-selected` y navegación con teclado (`ArrowLeft` / `ArrowRight`).
- Regiones `aria-live="polite"` para métricas, validaciones y QOE.
- Tema adaptativo (`prefers-color-scheme`) con selector manual (`Tema auto` / `Claro` / `Oscuro`), soporte `prefers-reduced-motion` y siluetas de patín embebidas vía `mask-image` sin fondo blanco.

---

## 5. Modelo de Datos & Persistencia (`localStorage`)

| Clave | Tipo | Propósito |
|---|---|---|
| `saltos` | `Array<JumpRecord>` (máx. 20) | Historial de saltos guardados |
| `saltos_vals_theme` | `'auto' \| 'light' \| 'dark'` | Preferencia de tema |
| `saltos_vals_prep` | `Record<string, boolean>` | Estado del checklist de grabación |

**Esquema de `JumpRecord`:**
```json
{
  "name": "Salto 1",
  "h": 28,
  "t": 0.478,
  "stars": 4,
  "img": "data:image/jpeg;base64,...",
  "note": "Buen filo externo",
  "date": "29/12/2026"
}
```
> **Consistencia del ranking:** tanto el renderizado en `Historial` como la exportación a CSV calculan las estrellas dinámicamente con `histStars(x, bestH)` respecto al récord vigente (`bestH`), evitando desfasajes cuando el usuario supera su mejor marca.

---

## 6. Limitaciones Conocidas & Riesgos

- **Videos en cámara lenta nativa:** si el celular grabó en *slow-motion* (120/240 fps reproducidos a 30 fps), $t$ medido es mayor al real e infla la altura estimada. Se mitiga con advertencia visible en `Comparar` y en el checklist de `Cómo grabar`.
- **Codecs del navegador:** archivos `HEVC/H.265` (algunos iPhone) pueden no decodificarse en ciertos navegadores de escritorio; se muestra mensaje de error controlado sugiriendo `MP4 (H.264)`.
- **Alcance del puntaje Rollart:** la planilla orientativa cubre QOE `-3` a `+2` (`0,1` a `0,6` puntos) y no sustituye la evaluación oficial de un panel técnico.

---

## 7. Métricas de Producto Sugeridas (Instrumentación v2)

*(Sin telemetría en v1.0 por privacidad; si se instrumenta con eventos anónimos opt-in en v2)*:
- **Activación:** `%` de sesiones que completan despegue + aterrizaje en al menos 1 video.
- **Engagement:** `%` de sesiones que comparan 2 saltos, usan `Espejar ↔`, recorte o superposición.
- **Retención / Valor:** tasa de guardado en historial, uso de `Ranking ★`, exportación CSV y descarga PNG.
- **Salud técnica:** tasa de eventos `video.onerror` por plataforma/navegador.

---

## 8. QA & Verificación

- **Validado en navegador local (`200 OK`, 0 errores de consola, 0 404):** estados iniciales en `0`, validaciones en vacío, checklist de grabación, planilla de juez (`Se cayó` + limpieza), navegación por teclado, responsive (`1024×720` y `375×812`) y temas claro/oscuro.
- **Pendiente de prueba manual con video real:** validación de decodificación, `requestVideoFrameCallback`, recorte virtual, superposición sincronizada y descarga PNG/CSV con grabaciones reales en iOS/Android/Desktop.

---

## 9. Roadmap (v2)

1. **Computer Vision client-side (IA):** detección automática de despegue y aterrizaje mediante *pose estimation* en el navegador (MediaPipe / TensorFlow.js).
2. **Catálogo multi-salto:** soporte para Axel, Metz, Salchow, Flip y Lutz con sus valores base Rollart.
3. **Alineación espacial en superposición:** desplazamiento X/Y y escala del segundo video cuando varía la distancia de cámara.
4. **Portabilidad:** importación de respaldo JSON/CSV para migrar el historial entre dispositivos.

---

## 10. Cómo ejecutar o desplegar

- **Uso local:** abrir [`index.html`](./index.html) en cualquier navegador moderno.
- **Deploy estático:** subir `index.html` y `README.md` a **GitHub Pages**, **Netlify Drop** o **Vercel**.
- **Video de referencia opcional:** alojar `base.mp4` junto a `index.html` y configurar la constante `REF` con `{ src: 'base.mp4', up: ..., down: ... }`.
