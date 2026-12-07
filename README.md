# Inventario · Grupo Surface — app instalable

App del inventario de almacenes para instalar en el celular. Funciona **con o sin señal**:

- **Buscar y escanear** responde al instante con la copia guardada en el celular.
- **Cada movimiento** (entrada, salida, traslado, conteo…) se guarda primero en el celular y se sube solo a la hoja de Google cuando hay conexión.
- El botón de arriba indica el estado: `✓` todo subido · `☁️ 2` subiendo · `📴 2` sin señal, 2 por subir · `⚠️ 1` revisar.

**Los datos no están aquí.** Este repositorio solo tiene la pantalla de la app. Los productos, el stock y los movimientos viven en la hoja de Google de la empresa, y sin usuario y PIN no se ve nada.

## Instalar en el celular
1. Abre el enlace de la app en **Chrome**.
2. Entra con tu usuario y PIN (la primera vez necesitas internet).
3. Menú ⋮ → **Instalar app** (o "Agregar a pantalla principal").

## Archivos
| Archivo | Para qué |
|---|---|
| `index.html` | Pantalla de la app (misma que la web, versión 2.4) |
| `offline.js` | Copia local, cola de movimientos y sincronización |
| `sw.js` | Guarda la app en el celular para abrirla sin señal |
| `manifest.webmanifest`, `icons/` | Nombre e ícono al instalarla |

Requiere el **Código.gs v2.8** en Apps Script. Con un Código.gs más antiguo la app funciona igual, pero el costo que escribas en ✏️ Editar datos no se guarda.

## Novedades 2.8 (07/12/2026)
- **Consultar → 🗂️ Ver por categoría:** elige TEC, MOB, HER… y ves cada producto con foto, **disponible** y **total** (disponible + en uso/prestado + revisión + para venta). Filtros por almacén, texto y "solo con stock", orden por nombre, código, disponibles o valor, y exportar a la hoja REPORTE.
- **Valor con y sin IGV:** en la ficha del producto, en la categoría y en Inicio. El costo guardado es **sin IGV**; el con IGV se calcula (18 %, se cambia en CONFIG → `IGV`).
- **Costo unitario editable** en ✏️ Editar datos: escribes el precio con o sin IGV y el otro se calcula solo.
