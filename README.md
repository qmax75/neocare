# NeoCare — Neonatal Digital Health

Portal web estático para centralizar aplicaciones, utilidades y recursos digitales orientados a la neonatología.

## Características

- Portada renovada con encabezado, hero, accesos rápidos y navegación responsive.
- Exploración por categorías alineadas con las categorías reales del catálogo.
- Herramientas destacadas con acceso directo a las tres aplicaciones publicadas.
- Catálogo administrado desde `apps.js`, con búsqueda, filtros y fichas informativas.
- Favoritos guardados localmente en el navegador.
- Recursos científicos vinculados con la documentación de las herramientas disponibles.
- Ventana modal con descripción, estado, versión, etiquetas y referencias.
- Sin backend ni dependencias JavaScript externas.
- Preparado para GitHub Pages.

## Herramientas publicadas

| Herramienta | Estado | Ruta |
|---|---|---|
| **Calculadoras de infusiones** | Disponible | `calculadoras-infusion.html` |
| **Nutrición Parenteral (NPT)** | Disponible | `calculadora-npt.html` |
| **NeoClinical** | Disponible | `neo-clinical.html` |
| Resto del catálogo | En desarrollo | — |

El catálogo y sus estados se administran en `apps.js`. No se deben marcar herramientas como disponibles hasta que su aplicación esté publicada y validada.

## Recursos y referencias

- NeoClinical: Kemper AR, et al. *Clinical Practice Guideline Revision: Management of Hyperbilirubinemia in the Newborn Infant 35 or More Weeks of Gestation*. Pediatrics. 2022;150(3):e2022058859. https://doi.org/10.1542/peds.2022-058859
- Calculadoras de infusiones: NeoWeb Infusions (https://www.neoweb.org.uk/Infusions), identificada como fuente de referencia en la ficha de la herramienta.

Las referencias visibles no sustituyen la revisión de vigencia, la validación institucional ni el juicio clínico profesional.

## Estructura principal

```text
neocare/
├── index.html
├── styles.css
├── script.js
├── apps.js
├── calculadoras-infusion.html
├── calculadora-npt.html
├── neo-clinical.html
├── README.md
└── assets/
    └── favicon.svg
```

## Desarrollo

El sitio es estático. Para incorporar una herramienta nueva, agregá su ficha en `apps.js`, asignale una categoría existente, indicá su estado real y completá descripción, ruta, etiquetas y referencias. No alteres fórmulas ni criterios clínicos sin revisión profesional y documentación verificable.

## Identidad visual e imágenes

La interfaz utiliza ilustraciones SVG propias y livianas para representar el cuidado neonatal, las herramientas clínicas, la nutrición parenteral y la monitorización. Los recursos se encuentran en `assets/` y se reutilizan en la portada, las tarjetas destacadas, los recursos científicos y los encabezados de las aplicaciones. Se priorizan gráficos vectoriales para mantener nitidez en pantallas de alta densidad y tiempos de carga reducidos.


## Centro científico y actualización editorial

NeoCare funciona como un repositorio permanente de consulta científica neonatal, además de publicar boletines quincenales.

- Centro de consulta: `centro-cientifico.html`.
- Boletines: `boletin-neonatal-01.html`, `boletin-neonatal-02.html`.
- Resúmenes individuales: `resumenes/`; cada página tiene URL canónica, metadatos Open Graph/Twitter, lectura técnica, explicación accesible para familias, limitaciones y enlace a la fuente original.
- Nueva síntesis de la edición del 1/12/2026: `resumenes/ecocardiografia-funcional-shock-neonatal-2026.html` (ensayo aleatorizado unicéntrico sobre ecocardiografía funcional en shock neonatal).
- Compartir: WhatsApp, Facebook, Web Share API y copia de la URL canónica. El menú nativo puede ofrecer Instagram si está disponible; el sitio no intenta publicar automáticamente en esa red.
- Navegación: el banner global enlaza al centro científico desde portada, herramientas, boletines y resúmenes.

### Criterios editoriales

Se registra el tipo de evidencia (guía, ensayo, cohorte, revisión o estudio exploratorio), población, diseño, desenlaces, limitaciones, sesgos y aplicabilidad. Las asociaciones no se presentan como causalidad y los resultados preliminares no se transforman en recomendaciones clínicas. El contenido es educativo y no reemplaza guías vigentes, protocolos institucionales ni juicio profesional.

### Flujo de publicación

Las nuevas ediciones se preparan en una rama separada y se proponen mediante Pull Request contra `main`. No se publica directamente en `main`; las interpretaciones clínicas y las páginas nuevas requieren revisión humana antes de su aprobación.


## Centro científico neonatal

NeoCare mantiene un repositorio permanente de investigación, revisiones, protocolos y guías neonatales. Las ediciones quincenales organizan las novedades, mientras que cada resumen conserva una URL individual con metadatos canónicos, lectura crítica, explicación accesible para familias y enlaces a la fuente original.

- Centro científico: https://qmax75.github.io/neocare/centro-cientifico.html
- Boletín N.º 03 (16 de diciembre de 2026): https://qmax75.github.io/neocare/boletin-neonatal-03.html
- Boletín N.º 02 (2 de diciembre de 2026): https://qmax75.github.io/neocare/boletin-neonatal-02.html
- Boletín N.º 01: https://qmax75.github.io/neocare/boletin-neonatal-01.html

Las páginas individuales incluyen enlaces funcionales para WhatsApp, Facebook, compartir mediante el menú nativo del dispositivo y copiar la URL canónica. Instagram no se publica automáticamente desde el sitio: depende de las opciones de compartir disponibles en cada dispositivo.

**Seguridad editorial:** el contenido es educativo, no es consejo clínico individual ni guía de tratamiento. No reemplaza protocolos locales, guías vigentes ni juicio profesional. Las publicaciones requieren revisión clínica humana antes de cualquier cambio asistencial.
