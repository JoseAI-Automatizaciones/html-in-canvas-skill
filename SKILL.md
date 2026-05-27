---
name: html-in-canvas
description: Crea páginas web que usan la API HTML-in-Canvas (texto/HTML real renderizado dentro de un <canvas> o escena WebGL, legible por IA, buscadores y lectores de pantalla). Genera demos 2D (drawElementImage) o 3D (Three.js HTMLTexture), las deja listas para deploy con su token de Origin Trial, y las sube a GitHub. Usar cuando el usuario pida un demo/página HTML-in-Canvas, "canvas legible por IA", texto dentro de WebGL, o experiencias 3D indexables.
---

# /html-in-canvas — Generador de páginas HTML-in-Canvas

Crea páginas que demuestran o usan la API **HTML-in-Canvas** (Origin Trial,
Chrome 148+): HTML real renderizado dentro de un canvas 2D o de una escena
WebGL, que sigue siendo **seleccionable, buscable (Ctrl+F), accesible e
indexable por agentes de IA**.

## Principio rector (no negociable)

Una página HTML-in-Canvas que solo "se ve bien" NO sirve: se ve igual que un
canvas con `fillText`. **El valor es invisible si no lo provocas.** Toda página
generada debe incluir una **prueba de legibilidad en vivo** que haga visible la
diferencia, por ejemplo:

- Botón "🤖 Que la IA lea esto" → extrae `element.innerText` del DOM bajo la
  textura y lo muestra (un agente haría exactamente eso).
- Toggle "HTML-in-Canvas ✅ / Canvas tradicional ❌" sobre el mismo objeto: el
  modo tradicional dibuja con `fillText` y la lectura devuelve vacío.
- Instrucción de seleccionar texto con el cursor / usar Ctrl+F (solo nativo).

## Flujo

1. **Tema y tipo** — preguntar qué demostrar y si es **2D** o **3D**:
   - 2D (`drawElementImage`): comparativas, tarjetas, dashboards planos. Más simple y robusto.
   - 3D (Three.js `HTMLTexture`): globos, libros, moléculas, escenas inmersivas.
2. **Copiar plantilla** — `templates/template-2d.html` o `templates/template-3d.html` a una carpeta nueva por demo.
3. **Personalizar** — contenido, estilos, y SIEMPRE la capa de prueba de legibilidad.
4. **README** — incluir instrucciones de flag local + registro de Origin Trial (abajo).
5. **GitHub** — `git init`, commit, `gh repo create JoseAI-Automatizaciones/<repo> --public --source=. --push`.
   - **Cuenta gh: JoseAI-Automatizaciones** (confirmar que es la activa con `gh auth status`).
   - **El deploy a Vercel lo hace el usuario**, no el agente. El agente solo hace push a GitHub.
6. **Origin Trial** — tras el deploy, guiar al usuario para registrar el token (ver abajo) y cablearlo en el `<meta>`.

## API verificada (Chrome 148+ / Three.js r184)

```js
// 2D
const t = ctx.drawElementImage(element, x, y);   // devuelve DOMMatrix
element.style.transform = t.toString();           // alinea DOM para clic/hover/selección
canvas.onpaint = () => { /* re-render cuando el HTML hijo cambia */ };
// <canvas layoutsubtree> habilita layout/hit-testing de los hijos
```

```js
// 3D (Three.js r184 vía CDN)
import * as THREE from 'three';
import { installHtmlInCanvasPolyfill } from 'three-html-render/polyfill';
installHtmlInCanvasPolyfill();                    // usa API nativa si existe; si no, la emula
const tex = new THREE.HTMLTexture(domElement);    // HTMLTexture está en el core
material.map = tex; /* ...; */ tex.needsUpdate = true; // tras cambiar el DOM
```

CDN pineado (verificado):
- `three`: `https://cdn.jsdelivr.net/npm/three@0.184.0/build/three.module.js`
- addons: `https://cdn.jsdelivr.net/npm/three@0.184.0/examples/jsm/`
- polyfill: `https://cdn.jsdelivr.net/npm/three-html-render@0.1.2/dist/polyfill.mjs`

Detección de soporte:
```js
const native = typeof CanvasRenderingContext2D.prototype.drawElementImage === 'function';
```

## Origin Trial (pasos para el usuario)

El token es **por origin** (cada subdominio de Vercel = su propio token).

1. Deploy en Vercel, copiar la URL final (`https://TU-DEMO.vercel.app`).
2. Registrar ese origin exacto en:
   https://developer.chrome.com/origintrials/#/view_trial/3478467762190286849
3. Pegar el token en el `<head>`:
   ```html
   <meta http-equiv="origin-trial" content="EL_TOKEN" />
   ```
4. Redeploy. En Chrome 148+ funciona sin flags.

Prueba local sin token: Chrome Canary/Brave + `chrome://flags/#canvas-draw-element` en Enabled.

## Reglas

- **Siempre incluir el polyfill en demos 3D** → la página renderiza aunque falte el token (modo degradado), y usa la API nativa cuando esté.
- **Framing responsivo**: alejar la cámara si `aspect < 1.1` para que nada quede fuera de pantalla.
- **Billboards**: `mesh.lookAt(camera.position)` por frame en paneles/etiquetas de texto para que siempre se lean.
- **Fuente HTML offscreen**: el elemento que alimenta la textura va en el DOM en `position:absolute; left:-10000px` (presente pero fuera de vista), nunca `display:none`.
- **Selección/Ctrl+F solo funcionan en modo nativo** (con token). Decirlo con honestidad; no prometer que funciona en polyfill.
- **No inventar datos**: etiquetar como "datos de muestra" lo que no sea real.

## Limitaciones (comunicar al usuario)
- Solo Chromium (Chrome/Brave) por ahora.
- No funciona con iframes cross-origin.
- Experimental: la API puede cambiar antes de ser estándar.

## Anti-patterns
- ❌ Página que solo se ve bonita sin prueba de legibilidad (no comunica el valor).
- ❌ Clics vía raycasting 3D para controles críticos → frágiles. Usar botones HTML del DOM.
- ❌ Prometer que el texto se selecciona/busca en modo polyfill.
- ❌ Hacer deploy a Vercel desde el agente (lo hace el usuario).
