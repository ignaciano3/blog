---
title: "Vale la pena self-hostear un LLM?"
description: "Ventajas y desventajas de mantener un LLM local y cuando hacerlo"
pubDate: "Nov 25 2026"
---

Una IA diseñada a tu medida que **automatiza tus trabajos manuales**, **evita pagar una suscripción** y mantiene tu **información privada** parece increíble. Sin embargo, hay costes que se tienen que tener en cuenta y también sus desventajas.

## Es totalmente posible

Existen varios modelos Open Source que uno puede hostear en servidores propios como un Nvidia DGX Spark, una Mac Mini o una laptop vieja que ya no utilizas. Los LLM Open Source son bastante buenos y capaces pero hay que aclarar: **no están a la altura de los de Claude, Google o Open AI.**

Existen casos como el de Revolout que cambiaron todas las suscripciones de Claude por modelos self-hosteados de GLM con un éxito notable.

## Puntos en contra

Hay que tener en claro que mantener un LLM medianamente inteligente en casa es **muy caro**. El modelo GLM 5.3 Flash usado por Revolout requiere más de 300 GB de GPU. Para tener de referencia, la mejor GPU para computadoras de escritorio tiene 32 GB de memoria (RTX 5090). Los LLM con pocos billions de parámetros, los livianos, no están a la altura de programar o hacer tareas minimamente complejas.

Pero para el caso de automatizaciones, en el que no se requiere *pensar mucho*, la cosa cambia mucho.

> Probablemente no necesites un LLM propio para lo que estás haciendo

## Cuándo en realidad estamos buscando otra cosa

Hay aplicaciones como n8n, make, etc. que sirven para conectar aplicaciones y reaccionar ante determinados sucesos. Por ejemplo:

1. Me llegó un mail a mi correo, quiero clasificarlo según el remitente y la urgencia.
2. Alguién completó el formulario de mi página web, quiero caracterizarlo según el tipo de LEAD.
3. etc.

Cabe destacar que todos estos también se pueden automatizar con Claude pero es más sencillo utilizar herramientas especializadas.

Puedes mantenerlos en una laptop normal sin problemas y corren 24/7 según tus necesidades.

## Casos de uso

Solo tendría mi propia IA en caso de que **mantuviera información crítica** (piensa en la información que no tendría que poder acceder Google) y **cantidad de uso muy alto** (ej. una empresa con decenas de desarrolladores). 

No lo tendría simplemente por ahorrarme los 20 USD de la suscripción ya que esos gastos los tendrías en electricidad o en el simple hecho de comprar todo el poder de cómputo. Para ahorrar costes recién lo tendría en cuenta para empresas multinacionales con cientos o miles de programadores.

## Conclusión

- Si la tarea que querés automatizar es del estilo: si A entonces B, probá utilizando n8n o similar.
- Si no es así entonces no se puede automatizar, quizás si una parte (volvé a la linea anterior) y otra con intervención humana.
- Si querés una IA que te ayude a programar, si no estás en una empresa gigante, quedate con las suscripciones que te va a salir mucho más barato.

# Referencia

https://daily.dev/posts/revolut-moves-about-2-000-engineers-to-self-hosted-glm-for-coding-xv3uxpqtr
https://akamas.io/resources/self-hosted-llm-tuning-revolut/
