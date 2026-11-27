---
title: "Hice mi primera skill para ChatGPT porque PageSpeed me daba tarea, pero no me decía por dónde partir"
date: 2026-11-27 00:00:00 -0300
permalink: /mi-primera-skill-para-chatgpt/
excerpt: "Cómo nació PageSpeed Audit y cómo usarla en Codex para convertir un informe de Google PageSpeed Insights en hasta tres mejoras que puedas probar."
categories: [Proyectos, Tecnología]
tags: [ChatGPT, Codex, PageSpeed Insights, WordPress, Rendimiento web]
toc: true
toc_label: "En este artículo"
---

Todo empezó con el sitio de la Dra. CRL. Estaba trabajando en WordPress, quería que la página cargara más rápido y abrí Google PageSpeed Insights para ver por dónde empezar. Ahí estaban el puntaje, las métricas y una lista de recomendaciones. Cerré el informe con más información que antes y con la misma pregunta. ¿Qué cambio primero?

Porque sí, puedo optimizar las imágenes, revisar el caché y activar la opción de «optimizar JavaScript» que encontré en un plugin. También puedo hacer las tres cosas de una, romper el menú en móvil y pasar la tarde averiguando cuál fue. En WordPress, a veces el botón más rápido es el de deshacer.

De ahí salió **PageSpeed Audit**, mi primera skill hecha para ChatGPT, pensada para usar en Codex. La hice para pasar de un informe lleno de números a una lista corta de cambios que pueda probar.

## Qué hace con el informe

Una skill es un conjunto de instrucciones reutilizables. En este caso, le enseña a Codex cómo leer un informe de PageSpeed y qué información necesito para decidir si vale la pena tocar algo. Le puedes dar una URL pública, un informe compartido, capturas o el JSON exportado. Empezó con WordPress, pero también sirve para revisar una tienda en Shopify, un sitio estático o una aplicación web pública.

Una de las primeras cosas que revisa es de dónde vienen los datos. PageSpeed puede mostrar, por un lado, lo que experimentaron visitas reales registradas por Chrome, cuando hay datos suficientes. Por otro, muestra una prueba de Lighthouse ejecutada en condiciones de laboratorio. Si la página tiene poco tráfico, puede que solo aparezcan datos del dominio completo o que falten datos de campo. Eso importa cuando la portada va bien, pero la página de producto se toma su tiempo.

El informe final propone **hasta tres mejoras**, con la evidencia detrás de cada una, dónde aplicarla y cómo comprobar si sirvió. Por ejemplo, si Lighthouse identifica la foto principal como el elemento que más tarda en aparecer, la skill puede sugerir revisar cuánto pesa y qué tamaño está enviando la plantilla al celular. Después de ajustar eso, vuelves a medir la misma URL en móvil. Así puedes revisar el efecto de ese cambio antes de ponerte a tocar el caché, las fuentes y todo lo que tenga un interruptor.

## Cuatro agentes para que alguien haga la pregunta incómoda

Cuando Codex admite subagentes de proyecto, la skill reparte el trabajo. Uno interpreta los datos de visitas reales, otro revisa Lighthouse, un tercero propone cambios según la plataforma y el cuarto revisa que el informe tenga cómo sostener lo que dice.

Ese último tiene mi parte favorita del trabajo. Si el informe asegura que un cambio va a ahorrar dos segundos, le toca preguntar «ya, ¿y de dónde sacaste los dos segundos?». Si tu entorno no admite subagentes, Codex puede hacer las mismas revisiones una por una.

## Cómo probarla

Dejé el repositorio público con las instrucciones de instalación. Puedes clonarlo y abrirlo en Codex, o copiar la skill a un proyecto que ya tengas. Una vez instalada, puedes pedirle algo así. [PageSpeed Audit en GitHub](https://github.com/lulubumps/pagespeed-audit-skill)

> Usa `$pagespeed-audit` para revisar mi sitio en móvil y escritorio. Dame hasta tres cambios prioritarios, dime dónde los harías y cómo comprobarías si funcionaron.

Para revisar un sitio entero, yo partiría por una URL de cada tipo de página que me importa. Una portada, un artículo y una ficha de producto pueden compartir dominio y cargar cosas completamente distintas. Y si ya tienes el informe abierto en otra pestaña, puedes pasarle ese mismo para empezar.

Mi primera skill nació porque quería saber qué hacer después de mirar el numerito. Ahora, cuando vuelvo a PageSpeed, la pregunta que más me interesa es otra. ¿Qué puedo cambiar hoy y cómo voy a saber si valió la pena?
