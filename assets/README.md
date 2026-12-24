# Identidad Visual y Guía del Banner — ShiarOwO

![Banner activo de ShiarOwO](./banner.png)

Documentación de referencia de la paleta de colores, especificaciones técnicas, decisiones de diseño y variantes guardadas para el perfil de GitHub [@Shiar-owo](https://github.com/Shiar-owo).

---

## Paleta de Colores — *Midnight Indigo & Burnished Copper*

Paleta complementaria cálido-fría diseñada para proyectar una estética **editorial tech** (sobria, memorable y legible tanto en modo claro como en modo oscuro de GitHub), combinando azules índigo profundos con acentos metálicos de cobre bruñido.

| Muestra | Nombre | HEX | Uso principal |
| :---: | :--- | :--- | :--- |
| ![#090F1F](https://img.shields.io/badge/%20-%23090F1F-090F1F?style=flat-square) | **Abyssal Midnight** | `#090F1F` | Borde exterior y profundidad de fondo |
| ![#0C1326](https://img.shields.io/badge/%20-%230C1326-0C1326?style=flat-square) | **Midnight Indigo** | `#0C1326` | Fondo base principal del banner |
| ![#16203B](https://img.shields.io/badge/%20-%2316203B-16203B?style=flat-square) | **Deep Blueprint Navy** | `#16203B` | Zona de iluminación suave y retícula derecha |
| ![#1B2A4A](https://img.shields.io/badge/%20-%231B2A4A-1B2A4A?style=flat-square) | **Slate Navy (UI)** | `#1B2A4A` | Fondo de badges secundarios (`LinkedIn`, `Focus`) |
| ![#26355D](https://img.shields.io/badge/%20-%2326355D-26355D?style=flat-square) | **Indigo Accent (UI)** | `#26355D` | Fondo de badges destacados (`Scopus`, `English B2`) |
| ![#D96B38](https://img.shields.io/badge/%20-%23D96B38-D96B38?style=flat-square) | **Burnished Copper** | `#D96B38` | Acento primario cálido, esquinas biseladas, hexágono interior y CTAs (`Email`, `Open to Work`) |
| ![#F2B077](https://img.shields.io/badge/%20-%23F2B077-F2B077?style=flat-square) | **Soft Copper Gold** | `#F2B077` | Brillos metálicos, texto eyebrow, trazos del zorro/patita e iconos de badges |
| ![#7C98FF](https://img.shields.io/badge/%20-%237C98FF-7C98FF?style=flat-square) | **Periwinkle Slate** | `#7C98FF` | Líneas arquitectónicas, extremo derecho del divisor y hexágono exterior frío |
| ![#9AA8D6](https://img.shields.io/badge/%20-%239AA8D6-9AA8D6?style=flat-square) | **Cool Slate Mist** | `#9AA8D6` | Subtítulo técnico y marcas de calibración |
| ![#F5F2EB](https://img.shields.io/badge/%20-%23F5F2EB-F5F2EB?style=flat-square) | **Warm Alabaster** | `#F5F2EB` | Tipografía principal (`ShiarOwO` y `Jhair Torres Chávez`), más suave que el blanco puro |

### Variables CSS listas para portafolio o web

```css
:root {
  --bg-abyssal: #090F1F;
  --bg-midnight: #0C1326;
  --bg-navy: #16203B;
  --surface-indigo: #1B2A4A;
  --surface-indigo-alt: #26355D;

  --accent-copper: #D96B38;
  --accent-copper-light: #F2B077;
  --accent-periwinkle: #7C98FF;

  --text-alabaster: #F5F2EB;
  --text-slate: #9AA8D6;
}
```

---

## Especificaciones Técnicas del Banner Final

* **Archivo activo:** `assets/banner.png` (copia exacta de `assets/banner-midnight-copper-fox.png`)
* **Dimensiones:** `1344 × 472 px`
* **Proporción:** `2.85 : 1` (panorámico compacto para no empujar el contenido del perfil debajo del pliegue)
* **Formato:** PNG optimizado (~653 KB), **strictly rectangular** (esquinas rectas de 90°)
* **Composición:** asimétrica editorial (60% bloque tipográfico a la izquierda / 40% emblema visual sobre retícula a la derecha)

---

## Contenido y Decisiones de Diseño

### Jerarquía de textos dentro del banner
1. **Rol y nivel (Eyebrow en cobre claro):** `JUNIOR BACKEND DEVELOPER` — comunica nivel y especialidad de inmediato para reclutadores.
2. **Marca personal (Wordmark principal):** `ShiarOwO` — identidad reconocible en GitHub.
3. **Divisor lineal degradado:** transición de cobre (`#D96B38`) a azul pizarra (`#7C98FF`) que une la identidad cálida con la ingeniería.
4. **Nombre completo:** `Jhair Torres Chávez` — vínculo directo con CV y LinkedIn.
5. **Stack core:** `Java · Spring Boot · PostgreSQL · Docker` — las 4 palabras clave principales de búsqueda en vacantes backend Java.

> La información cambiante o clickable (`Open to Work · Remote (UTC-5)`, `English B2 Cambridge`, LinkedIn, correo, Scopus y demo de Semestr) se dejó **fuera de la imagen** como badges en el `README.md` raíz para mantener el banner limpio y facilitar futuras actualizaciones sin regenerar el gráfico.

### Simbolismo visual
* **Marco arquitectónico tipo *blueprint*:** líneas dobles finas, retícula sutil, miras de esquina y marcas de calibración que evocan precisión de ingeniería.
* **Esquinas biseladas en cobre metálico:** enmarcan los 4 lados del rectángulo con contraste cálido sin recargar el centro.
* **Emblema derecho (Escudo Hexagonal + Zorro y Patita):**
  * **Hexágonos concéntricos superpuestos:** guiño directo a **Arquitectura Hexagonal** y diseño modular.
  * **Zorro geométrico con cola y patita:** sello personal estilizado de `ShiarOwO`, integrado con el mismo grosor de línea que el marco técnico.

---

## Catálogo de Propuestas en `assets/`

| Archivo | Paleta | Descripción |
| :--- | :--- | :--- |
| `banner.png` | Midnight Indigo & Burnished Copper | **Banner activo actual** (idéntico a `banner-midnight-copper-fox.png`) |
| `banner-midnight-copper-fox.png` | Midnight Indigo & Burnished Copper | Versión final con textos Junior Backend + escudo hexagonal zorro/cola/patita |
| `banner-midnight-copper.png` | Midnight Indigo & Burnished Copper | Variante con anillos concéntricos y zorro origami |
| `banner-editorial-signature.png` | Obsidian Teal, Skobeloff & Borgoña | Propuesta editorial en `#007A74` + borgoña `#6E162B` + champagne |
| `banner-burgundy-circuit.png` | Skobeloff & Borgoña/Rubí | Marco completo de circuitos con patitas y hexágonos |
| `banner-burgundy-gold.png` | Skobeloff, Borgoña & Dorado | Marco angular tech con destellos dorados |
| `banner-terracotta-coral.png` | Skobeloff & Terracota/Coral | Marco completo Tech + Furry con acentos coral |
| `banner-plum-magenta.png` | Skobeloff & Ciruela/Magenta | Marco nocturno Tech + Furry con acentos magenta |
| `banner-minimal-amber.png` | Skobeloff & Ámbar | Versión minimalista con decoración lateral y centro limpio |
| `banner-furry-cozy.png` | Skobeloff & Luz Cálida | Ilustración digital de zorro/lobo developer en escritorio |

### Cómo cambiar el banner activo
Actualiza el atributo `src` en la línea 3 de [`../README.md`](../README.md) (por ejemplo, `./assets/banner-editorial-signature.png`) o reemplaza `assets/banner.png` por la variante deseada.
