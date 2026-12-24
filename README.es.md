[简体中文](README.md) · [English](README.en.md) · **Español** · [日本語](README.ja.md)

![Hokkaido · proyectos y apuntes](assets/hero.svg)

Trabajo sobre todo con C++ y Python. En mis repositorios también hay un sistema Java de planificación, una extensión de Chrome y proyectos de modelización. Aquí presento algunos con enlaces al código, las pruebas o el material original.

[Portafolio](https://hokkaidoooo.github.io/es/) · [Apuntes](https://hokkaidoooo.github.io/blog/es/) · [Todos los repositorios](https://github.com/Hokkaidoooo?tab=repositories)

## Proyectos destacados

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.es.md) · Prototipo de atención al cliente.** Cada conversación queda asociada a una versión publicada de las fuentes, y las respuestas pueden remitir a una página y a la huella del documento. Comparé un flujo de dos roles en LangGraph con una línea base de un solo investigador. El servidor calcula la elegibilidad, el importe y el estado de un reembolso; las operaciones de demostración requieren confirmación. [Arquitectura](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [Evaluación](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[Servidor HTTP para Linux en C++17](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.es.md) · epoll y grupo de hilos.** Un hilo epoll conserva los sockets y analiza las peticiones de forma incremental. Los trabajadores procesan los datos de cada petición y devuelven el resultado mediante eventfd; si se llena la cola acotada, el servidor responde con 503. En el runner Ubuntu de CI, con cuatro núcleos lógicos, hey midió 12.409 peticiones/s con concurrencia 64 y P50 de 4,9 ms. [Flujo de peticiones](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [Pruebas de carga](https://github.com/Hokkaidoooo/cpp-http-server#性能) · [Compilación y pruebas](https://github.com/Hokkaidoooo/cpp-http-server#linux-构建与验证入口)

**[Riesgo en cadenas de suministro y análisis crediticio](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.es.md) · Proyecto de la Guangzhou ICBC Cup.** Primer puesto en la fase preliminar y en la final. El proyecto usa NetworkX para analizar relaciones entre proveedores y propagación del riesgo, y aplica reglas de crédito explícitas para generar informes. El material del concurso está separado del caso sintético de demostración. [Resultados y alcance](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [Caso sintético](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

## Más proyectos

- [Planificación de necesidades de materiales](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.es.md): calcula necesidades por período a partir de una lista de materiales multinivel, inventario, plazos y reglas de lote. Cada plan se guarda en una transacción y se revierte si hay un error. [Cálculo y límites](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程) · [Pruebas de base de datos](https://github.com/Hokkaidoooo/mrp-system/blob/main/docs/optimization-validation.md)
- [Exportador de columnas de Zhihu](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.es.md): guarda las columnas que ya tienes permiso para leer como Markdown, HTML sin conexión e imágenes locales. No solicita acceso a cookies y permite reintentar capítulos concretos. [Uso](https://github.com/Hokkaidoooo/zhihu-column-exporter#使用) · [Descarga](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- [Planificación de levantamientos multihaz](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.es.md): trabajo de nuestro equipo para el problema B del CUMCM 2023. Una revisión independiente detectó un borde sin cubrir en el plan original de 32 líneas; una alternativa verificada de 34 cubre toda la anchura. [Geometría y comprobaciones](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [Artículo del concurso](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)
- [Laboratorio de sistemas](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.es.md): permite recorrer el reemplazo de caché, la paginación x86-64 y TCP Reno. [Abrir el laboratorio](https://hokkaidoooo.github.io/cs-systems-lab/)
- [Portal de noticias universitarias](https://github.com/Hokkaidoooo/campus-news-portal/blob/main/README.es.md): frontend Vue 2 y panel de administración Servlet/JSP.
- [El tiempo en Nankín](https://github.com/Hokkaidoooo/nanjing-weather-visualization/blob/main/README.es.md): gráficos mensuales y nube de palabras a partir de 365 registros de 2023.

## Contribuciones de código abierto

- [Kaiwu-PyTorch-Plugin #2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786), [#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787), [#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788) y [#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789): correcciones y pruebas para marcas de entrenamiento, exportación bfloat16, strides negativos de NumPy y checkpoints inválidos. Los cuatro esperan revisión.
- [IvorySQL #4481](https://github.com/IvorySQL/IvorySQL/pull/4481): soporte de EXTRACT para intervalos YEAR TO MONTH con pruebas de regresión. Pendiente de revisión.
- [mksglu/context-mode #1251](https://github.com/mksglu/context-mode/issues/1251): informe sobre instalaciones repetidas de dependencias de hooks en Windows y ventanas de consola visibles brevemente.
