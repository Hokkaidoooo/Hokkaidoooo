# Hokkaido

[简体中文](README.md) · [English](README.en.md) · **Español** · [日本語](README.ja.md)

Trabajo en programación de sistemas, servicios de backend y agentes de IA cuyas respuestas y acciones se puedan verificar. Uso principalmente C++17, Python y Linux. Me interesan las preguntas que se pueden comprobar: ¿qué hilo controla una conexión?, ¿qué pasaje respalda una respuesta?, ¿qué zona queda sin medir?

[Portafolio](https://hokkaidoooo.github.io/es/) · [Apuntes](https://hokkaidoooo.github.io/blog/es/) · [Todos los repositorios](https://github.com/Hokkaidoooo?tab=repositories)

## Proyectos destacados

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.es.md) · Atención al cliente con respuestas trazables.** Cada consulta queda vinculada a una versión publicada de la base de conocimiento. La respuesta remite a una página y a la huella de su fuente. En LangGraph, un rol reúne las pruebas y otro las contrasta. El servidor calcula los reembolsos y los cambios de estado; para ejecutar una operación de demostración hace falta confirmación. [Arquitectura](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [Evaluación](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [Versión 0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[Servidor HTTP para Linux en C++17](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.es.md) · ¿Quién controla la conexión?** Un solo hilo epoll conserva los sockets y analiza las peticiones a medida que llegan. Los hilos de trabajo reciben datos, devuelven resultados por una cola y notifican mediante eventfd. Si la cola de trabajo se llena, el servidor responde con 503. En la máquina de CI documentada, con cuatro núcleos lógicos, `GET /` alcanzó una mediana de 12 409 peticiones/s con concurrencia 64 y una latencia P50 de 4,9 ms. [Pruebas de rendimiento](https://github.com/Hokkaidoooo/cpp-http-server/tree/main/bench)

**[Planificación de necesidades de materiales](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.es.md) · De la lista de materiales a las órdenes planificadas.** El servicio Java desglosa la demanda multinivel y considera el inventario, los plazos y los tamaños de lote. Cada ejecución parte de una única instantánea y guarda el resultado en una transacción. Los ciclos, datos ausentes y desbordamientos generan errores explícitos. [Pruebas de base de datos y despliegue](https://github.com/Hokkaidoooo/mrp-system/blob/main/docs/optimization-validation.md)

**[Exportador de columnas de Zhihu](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.es.md) · Lectura sin conexión.** Esta extensión de Chrome guarda las columnas que ya tienes permiso para leer en Markdown, HTML sin conexión e imágenes locales. Utiliza tu sesión habitual sin solicitar acceso a las cookies y permite reintentar solo los capítulos que fallaron. [Descarga](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)

**[Riesgo en cadenas de suministro y análisis crediticio](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.es.md) · Seguir el riesgo de una empresa a otra.** El proyecto obtuvo el primer puesto tanto en la fase preliminar como en la final de la Guangzhou ICBC Cup. Este paquete de Python relaciona indicadores financieros y dependencias entre proveedores con reglas de crédito explícitas. El caso sintético es reproducible y está separado de los materiales reales del concurso. [Resultados y límites](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [Informe de ejemplo](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/examples/results/report.md) · [Entrega de la final](https://github.com/Hokkaidoooo/supply-chain-risk-core/tree/main/case-studies/finals)

**[Planificación de levantamientos multihaz](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.es.md) · Problema B del CUMCM 2023.** Nuestro equipo de tres personas modeló la cobertura de un sonar sobre un fondo marino inclinado. El repositorio conserva el trabajo original y una comprobación independiente del solapamiento. En el problema 3, al plan histórico de 32 líneas le queda un borde sin cubrir; la alternativa verificada de 34 líneas cubre toda la anchura. [Trabajo original (PDF en chino)](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)

## Contribuciones de código abierto

- [Kaiwu-PyTorch-Plugin #2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786), [#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787), [#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788) y [#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789): correcciones y pruebas de regresión para las marcas de entrenamiento, la exportación bfloat16, las vistas NumPy con stride negativo y los checkpoints inválidos. Los cuatro esperan revisión.
- [IvorySQL #4481](https://github.com/IvorySQL/IvorySQL/pull/4481): soporte de `EXTRACT` para intervalos YEAR TO MONTH con pruebas de regresión. Espera revisión.
- [mksglu/context-mode #1251](https://github.com/mksglu/context-mode/issues/1251): informe y diagnóstico de instalaciones repetidas de dependencias de hooks en Windows y ventanas de consola visibles brevemente.

## Otros proyectos

- [Laboratorio de sistemas](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.es.md): observa el reemplazo de caché, la paginación x86-64 y TCP Reno paso a paso. [Abrir el laboratorio (chino)](https://hokkaidoooo.github.io/cs-systems-lab/)
- [Portal de noticias universitarias](https://github.com/Hokkaidoooo/campus-news-portal/blob/main/README.es.md): noticias en Vue 2 y administración de contenidos con Servlet/JSP.
- [El tiempo en Nankín](https://github.com/Hokkaidoooo/nanjing-weather-visualization/blob/main/README.es.md): gráficos mensuales y una nube de palabras a partir de 365 registros diarios de 2023.
- [Informe de incidencia en context-mode para Windows](https://github.com/mksglu/context-mode/issues/1251): diagnóstico de instalaciones repetidas de dependencias de hooks y ventanas de consola que se abrían brevemente.
