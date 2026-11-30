---
title: "Hice mi primera skill para ChatGPT porque PageSpeed me daba tarea, pero no me decía por dónde partir"
date: 2026-11-27 00:00:00 -0300
last_modified_at: 2026-11-30 00:00:00 -0300
permalink: /mi-primera-skill-para-chatgpt/
excerpt: "Cómo nació PageSpeed Audit y cómo usarla para revisar Lighthouse, compartir un informe en PDF y seguir los problemas después de un despliegue."
categories: [Proyectos, Tecnología]
tags: [ChatGPT, Codex, Claude, PageSpeed Insights, WordPress, Rendimiento web]
toc: true
toc_label: "En este artículo"
---

Todo empezó con el sitio de la Dra. CRL. Estaba trabajando en WordPress, quería que la página cargara más rápido y abrí Google PageSpeed Insights para ver por dónde empezar. Ahí estaban el puntaje, las métricas y una lista de recomendaciones. Cerré el informe con más información que antes y con la misma pregunta. ¿Qué cambio primero?

Porque sí, puedo optimizar las imágenes, revisar el caché y activar la opción de «optimizar JavaScript» que encontré en un plugin. También puedo hacer las tres cosas de una, romper el menú en móvil y pasar la tarde averiguando cuál fue. En WordPress, a veces el botón más rápido es el de deshacer.

De ahí salió **PageSpeed Audit**, mi primera skill hecha para ChatGPT, pensada para usar en Codex. La hice para pasar de un informe lleno de números a una lista corta de cambios que pueda probar.

## Qué hace con el informe

Una skill es un conjunto de instrucciones reutilizables. En este caso, le enseña al asistente cómo leer un informe de PageSpeed y qué información necesito para decidir si vale la pena tocar algo. Le puedes dar una URL pública, un informe compartido, capturas o el JSON exportado. Empezó con WordPress, pero también sirve para revisar una tienda en Shopify, un sitio estático o una aplicación web pública.

Una de las primeras cosas que revisa es de dónde vienen los datos. PageSpeed puede mostrar, por un lado, lo que experimentaron visitas reales registradas por Chrome, cuando hay datos suficientes. Por otro, muestra una prueba de Lighthouse ejecutada en condiciones de laboratorio. Si la página tiene poco tráfico, puede que solo aparezcan datos del dominio completo o que falten datos de campo. Eso importa cuando la portada va bien, pero la página de producto se toma su tiempo.

El informe final propone **hasta tres mejoras**, con la evidencia detrás de cada una, dónde aplicarla y cómo comprobar si sirvió. Por ejemplo, si Lighthouse identifica la foto principal como el elemento que más tarda en aparecer, la skill puede sugerir revisar cuánto pesa y qué tamaño está enviando la plantilla al celular. Después de ajustar eso, vuelves a medir la misma URL en móvil. Así puedes revisar el efecto de ese cambio antes de ponerte a tocar el caché, las fuentes y todo lo que tenga un interruptor.

## Cuatro agentes para que alguien haga la pregunta incómoda

En Codex y Claude Code, cuando el entorno admite subagentes de proyecto, la skill reparte el trabajo. Uno interpreta los datos de visitas reales, otro revisa Lighthouse, un tercero propone cambios según la plataforma y el cuarto revisa que el informe tenga cómo sostener lo que dice.

Ese último tiene mi parte favorita del trabajo. Si el informe asegura que un cambio va a ahorrar dos segundos, le toca preguntar «ya, ¿y de dónde sacaste los dos segundos?». En los chats web, el asistente puede hacer las mismas revisiones una por una.

## Qué cambió desde que la publiqué

La primera versión estaba pensada para Codex. Ahora también puedes cargarla en **ChatGPT** y **Claude.ai** si tu cuenta permite instalar habilidades, o abrir el proyecto en **Claude Code**. Es el mismo flujo que armé para revisar PageSpeed y lo puedes volver a usar cada vez que tengas una página que medir.

Sigo partiendo con el informe de hasta tres mejoras. Si estoy revisando un rediseño o quiero comprobar qué pasó después de un despliegue, también puedo pedir una **auditoría completa** en Codex o Claude. Ese modo revisa las cuatro categorías de Lighthouse —rendimiento, accesibilidad, buenas prácticas y SEO— y deja anotado qué queda por comprobar a mano. El informe conserva los identificadores de las auditorías para que puedas encontrar cada hallazgo en el resultado original. También distingue lo que Lighthouse observó de lo que todavía es una hipótesis sobre la causa.

También agregué un script de Python que consulta la API de PageSpeed Insights, resume los JSON y compara dos mediciones. Y en el modo completo hay cuatro revisiones más. Ayudan a elegir qué páginas medir, ubicar dónde tocar cada cosa, revisar el costo de los scripts de terceros y comprobar si un despliegue empeoró algo. Las guías cubren desde WordPress y WooCommerce hasta Shopify, Drupal, Joomla, Wix, Squarespace, Webflow, Adobe Commerce, PrestaShop y CMS headless. La idea es ubicar el cambio donde corresponde, sea en un tema, un plugin o un servicio externo, y dejar por escrito cómo comprobarlo y cómo revertirlo si hace falta.

## Un resumen en el chat y un PDF para compartir

En el modo completo, Codex y Claude pueden dejar las prioridades en el chat y el detalle en un **PDF descargable**. El pie de cada página identifica la IA que preparó la auditoría, acredita a Lulubumps y muestra la fecha y hora de la medición con un enlace a PageSpeed cuando esos datos se pueden verificar. Si mediste varias páginas o dispositivos, el informe lista las fuentes de cada prueba. Si partiste con una captura sin fecha o con un JSON sin enlace compartido, el PDF deja constancia de lo que falta.

El generador de PDF usa ReportLab cuando está disponible. Es opcional para usar la skill y, si el entorno no puede crear el archivo, igual te queda el resumen en el chat.

## Qué pasó después de tocar el sitio

Ahora puedo volver con los informes de antes y después y seguir **cada hallazgo**. La skill lo identifica por la URL final, el dispositivo, la categoría y el ID de auditoría. A partir de ahí puede marcarlo como resuelto, mejorado, sin cambios, empeorado, nuevo o sin verificar.

Si en la segunda medición falta un chequeo, queda sin verificar. Si una prueba fue en móvil y la otra en escritorio, cambió la URL final o la versión de Lighthouse, o una de las ejecuciones quedó bloqueada, el comparador evita sacar diferencias de métricas entre esas dos pruebas. Esa revisión viene bien cuando el menú volvió a abrir y uno ya estaba listo para cantar victoria.

## Cómo probarla

La descarga oficial es gratuita y el proyecto tiene licencia **MIT**. En GitHub dejé la instalación para cada entorno. [PageSpeed Audit en GitHub](https://github.com/lulubumps/pagespeed-audit-skill#instalación)

| Dónde | Cómo empezar |
| --- | --- |
| ChatGPT | Carga el ZIP desde **Plugins → Habilidades** si tu cuenta tiene habilitada la carga. |
| Claude.ai | Carga el ZIP desde **Customize → Skills** con la ejecución de código habilitada. |
| Codex | Abre el repositorio como proyecto e invoca `$pagespeed-audit`. |
| Claude Code | Abre el repositorio como proyecto e invoca `/pagespeed-audit`. |

Para generar el ZIP base desde el repositorio, ejecuta `python3 tools/build_claude_zip.py`. Para el modo completo en Claude.ai, agrega `--full` y carga `dist/pagespeed-audit-full.zip`. En Windows puedes usar `py -3` si ese es tu lanzador de Python. Si ya tienes el ZIP preparado, puedes cargarlo en el navegador sin instalar Git ni Python. El README también trae los pasos para macOS, Linux y Windows. [Guía de instalación](https://github.com/lulubumps/pagespeed-audit-skill#instalación)

Una vez instalada, puedes pedirle algo así.

> Usa la skill `pagespeed-audit` para revisar mi sitio en móvil y escritorio. Dame hasta tres cambios prioritarios, dime dónde los harías y cómo comprobarías si funcionaron.

Para probar el seguimiento después de un cambio, puedes adjuntar ambos informes y pedir esto.

> Usa `pagespeed-audit` en modo de auditoría completa. Compara estos informes de la misma página en móvil, dime qué hallazgos cambiaron y entrégame un resumen en el chat y el detalle en PDF.

Si el chat no puede medir la URL, puedes correr la prueba en [Google PageSpeed Insights](https://pagespeed.web.dev/) y compartir el enlace al informe, las capturas o el JSON.

El repo ya usa el ícono de PageSpeed Insights y tiene documentación en seis idiomas. Para mantener alineadas las versiones, Codex es la fuente de la extensión y hay un script que sincroniza la de Claude. Las pruebas del proyecto comprueban esa sincronización y el contenido del ZIP completo, y revisan los pies de página y enlaces del PDF cuando ReportLab está instalado. [Repositorio y pruebas](https://github.com/lulubumps/pagespeed-audit-skill#pruebas)

Para revisar un sitio entero, yo partiría por una URL de cada tipo de página que me importa. Una portada, un artículo y una ficha de producto pueden compartir dominio y cargar cosas completamente distintas. Y si ya tienes el informe abierto en otra pestaña, puedes pasarle ese mismo para empezar.

Mi primera skill nació porque quería saber qué hacer después de mirar el numerito. Ahora, cuando vuelvo a PageSpeed, la pregunta que más me interesa es otra. ¿Qué puedo cambiar hoy y cómo voy a saber si valió la pena?
