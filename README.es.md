[简体中文](README.md) · [English](README.en.md) · **Español** · [日本語](README.ja.md)

# Hokkaido

Trabajo principalmente con C++ y Python en servicios backend, aplicaciones de IA y herramientas prácticas, además de apuntes sobre sistemas informáticos y notas de proyectos.

[Portafolio](https://hokkaidoooo.github.io/es/) · [Blog](https://hokkaidoooo.github.io/blog/es/) · [Todos los repositorios](https://github.com/Hokkaidoooo?tab=repositories)

## Proyectos destacados

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.es.md)** — Prototipo de soporte con IA y trazabilidad de fuentes
Cada conversación queda vinculada a una versión publicada de los documentos para remitir cada respuesta a su página y origen exactos. Combina búsqueda léxica y semántica con un flujo LangGraph de dos roles; la elegibilidad, los importes y los estados de reembolso se resuelven mediante reglas en el servidor.
[Arquitectura](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [Evaluación](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[cpp-http-server](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.es.md)** — Servidor HTTP para Linux en C++17
Un único hilo `epoll` gestiona las conexiones y analiza las peticiones de forma incremental; un grupo de hilos acotado procesa la lógica y devuelve respuestas mediante `eventfd` (responde `503` si la cola se llena). Alcanzó 12.409 peticiones/s en `GET /` (P50 de 4,9 ms) con concurrencia 64 en un runner CI Ubuntu de 4 núcleos, con sesiones en MongoDB y almacenamiento atómico de PNG.
[Arquitectura](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [Pruebas de carga](https://github.com/Hokkaidoooo/cpp-http-server#性能)

**[supply-chain-risk-core](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.es.md)** — Riesgo en cadenas de suministro y análisis crediticio
Primer puesto en la fase preliminar y en la final del 5.º Concurso de Algoritmos de Pazhou (categoría Guangzhou ICBC Cup). Usa NetworkX para modelar relaciones entre proveedores y propagación del riesgo, combinando indicadores financieros y reglas crediticias para generar informes en varios formatos.
[Resultados](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [Demo sintética](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

**[cs-systems-lab](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.es.md)** — Laboratorio interactivo de sistemas informáticos
Permite explorar en el navegador el reemplazo de caché (comparando LRU y FIFO sobre la misma secuencia), la paginación x86-64 de cuatro niveles y el control de congestión TCP Reno.
[Abrir laboratorio](https://hokkaidoooo.github.io/cs-systems-lab/)

## Herramientas y otros proyectos

- **[zhihu-column-exporter](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.es.md)**: extensión de Chrome para exportar columnas accesibles de Zhihu a Markdown, HTML sin conexión e imágenes locales con reintento por capítulo. [Descargar](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- **[mubu-exporter](https://github.com/Hokkaidoooo/mubu-exporter/blob/main/README.es.md)**: convierte esquemas de Mubu en Markdown portable conservando carpetas, tablas, fórmulas e imágenes locales. [v0.1.0](https://github.com/Hokkaidoooo/mubu-exporter/releases/tag/v0.1.0)
- **[aistudio-paper-reader](https://github.com/Hokkaidoooo/aistudio-paper-reader/blob/main/README.es.md)**: extensión de Chrome/Edge que mejora la lectura de respuestas largas en Google AI Studio y exporta pares seleccionados a Markdown. [Descargar](https://github.com/Hokkaidoooo/aistudio-paper-reader/releases/latest)
- **[mrp-system](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.es.md)**: proyecto académico en Java / Struts2 / Hibernate que calcula necesidades por período a partir de BOM multinivel, inventario, plazos y reglas de lote en una única transacción. [Notas de cálculo](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程)
- **[cumcm-2023-multibeam](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.es.md)**: proyecto en equipo para el problema B del CUMCM 2023; una verificación posterior detectó un hueco en el borde del plan original de 32 líneas y validó una solución de 34 líneas con cobertura completa. [Geometría](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [Artículo](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)

## Contribuciones de código abierto

- **Kaiwu-PyTorch-Plugin**: [#2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786), [#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787), [#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788), [#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789) — correcciones y pruebas de regresión para marcas de entrenamiento, exportación bfloat16, strides negativos de NumPy y checkpoints inválidos (PR abiertos)
- **IvorySQL**: [#4481](https://github.com/IvorySQL/IvorySQL/pull/4481) — soporte de `EXTRACT` para intervalos `YEAR TO MONTH` con pruebas de regresión (PR abierto)
- **mksglu/context-mode**: [#1251](https://github.com/mksglu/context-mode/issues/1251) — informe sobre instalaciones repetidas de dependencias de hooks en Windows y destellos breves de consola
