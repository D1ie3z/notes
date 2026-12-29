---
title: As a manual hacker
sidebar_position: 1
---

## Contexto

Es inevitable el uso de la herramienta. No solo es enfocarse en hackear la IA sino usarla como sidekick para hackear y aprender mejor.

Pero no solo es decirle:

> Hack, found crits and make no mistakes, make no mistakes, make no mistakes

Así es todo tiene su chiste y el configurar tu entorno de IA es una de la miles de **HABLIDADES** como hacker.

### ¿A que te refieres?

Imagina que quieres aprender o hackear algo que nunca has visto, si eres manual cómo yo pues haces tu research, tienes dudas, buscas, buscas, resuelves esa duda.

O hay archivos que tardas días leyendo y comprendiendo o inclusive por fatiga visual pues los ignoras y dentro de esos archivos hay info que te permite enumerar más rapido que intentar adivinar.

Para eso puedes usar la IA para potenciar esa cantidad masiva de info y que te la digiera para automatizar esas tareas tediosas o que ignoras.


### Pero ¿cómo?

Ya dije, no es "IA hackea", el agente no tiene contexto. Se lo tienes que dar tú, pero ese contexto tiene una arquitectura que muchos pasamos por alto. Antes de entrar a detalle con eso quiero que tengas en cuenta esto:

Supon que tienes una empresa y en esa empresa tienes empleados y esos empleados tienen responsabilidades diferentes:

- Ventas
-  TI
-  RH

No vas a poner al de TI a vender JAJAJAJA o al de RH a hackear... Lo mismo pasa acá le dices a un agente "hackea", pero pues ¿como?, con que ¿tools?, con que ¿info?

Debes ser especifico en las instrucciones y detallado porque el objetivo de la IA es entregar resultados, pon que tiene 20 checks o pasos para realizar una acción la IA solo hará 4 y te dirá ya quedó jefe... Y luego si a esa misma le pones a realizar otra cosa pues se va a apendejar.

Entonces... En cuestíon de hacking debes tener expertos en ingenería inversa, explotar ciertas vulnerabilidades en especifico y eso significa tener mini agentes (empleados) que realizan tareas especificas y dan resultados especificos para que los otros agentes lo tomen para realizar sus tareas...

> ¿Me entiendes?

A uno lo pones a hacer recon, pero debes especificarle bien por skills y cada skill debe tener su subskill y es una arquitectura especifica para que cumpla tal y como quieres (y sin gastar tanto).

Vamonos a infosec: hay un equipo de riesgos, el de riesgos le comenta eso al equipo de pentest y ese equipo ejecuta pruebas que le dice al de mitigaciónes y el de mitigaciones pues... mitiga.

Para que los resultados sean mejores cada equipo (agente) debe tener algo especifico.

Dicho esto...

## Cómo lo uso ya en practica cabron mucho texto

A ver mi desesperadito o si leíste todo pues te quiero mucho y sino pues léelo.

Voy a tratar de ordenar esto para ir de la mano sobre que es cada cosa y que usar.

### TUI VS GUI

Todo mundo de IT conoce Chat GPT o Claude y sino pues ¿Vives debajo de una piedra?


No voy a entrar a detalle sobre cada uno pero en resumen son proveedores de IA. Tal vez conoces esto:

![GUI de un asistente de IA](./img/Pasted%20image%2020261228140436.webp)

Eso es el GUI (Graphical User Interface): interfaz web o de escritorio con pestañas, visores de archivos, árboles de proyecto, previsualizaciones y controles visuales. 

Y esto es el TUI (Interfaz de Texto Interactiva): una app dentro de la terminal con zonas/paneles, bucles de herramientas, diffs y aprobaciones en tiempo real (el modo interactivo por defecto de Claude Code).

![TUI de un asistente de IA](./img/Pasted%20image%2020261228140749.webp)

Lo menciono porque vas a ver articulos o PoCs o cosillas que digan en tu TUI haz esto basicamente es esa madre :))


### Tools a ocupar 

Esta nota la voy a ir actualizando conforme voy probando cosas no es definitiva pero pues para que te des una idea. Voy a ir probando porque banda usa multiples modelos y así y el punto tambien es no quedar en la ruina XD. Soy fan de lo que es gratis sabes.

- Algun TUI o GUI que permita soportar las skills que construyas. (Ya sea Claude code, Codex, Opencode, etc...) 
- Un orquestador: **es el agente "cerebro" que recibe una tarea compleja, la divide en subtareas, las delega a subagentes especialistas y consolida sus resultados**.
- Tu arsenal (tus tools que ya usas we, nmap, un proxy, yo que sé)

### Entremos en detalles...

Haz escuchado "framework", "Hackbot" y todas esas palabras, pero no sabes que pedo... No te preocupes yo tampoco la cachaba y de hecho hasta me hartaba porque todo munco está sobre de eso, por eso esta nota porque en lugar de mandarlo por un tubo es implementarlo cómo un hacker manual. Mi objetivo no es construir o instruirte a hacer el framework que hackea solo y te hace millonario 24/7 porque pues... nop, siento y pues soy pendejo tal vez que es una quemadera de dinero, muchisimos falsos positivos, un opsec terrible y ruido por doquier.

El punto es integrarla como habilidad (sin hacerte dependiente de ella porque pues... paranoia, he visto yo robot y no acaba bien LOL)

### ¿Para que podemos usar la IA?

- Automatizar: Podemos automatizar flujos complejos, Codear, etc..
- Analizar: Analizar código y vulnes así comunes.
- Intuir: ayudarte a testearte a la par. AQUÍ ES DONDE TU POTENCIAS TU APRENDIZAJE.

> Tu imaginación es el limite pero hasta ahora puedo identificar eso

### ¿Hackbot?

Crear algo que nos haga el trabajo y cobrar nomas ¿Es posible? SI, y no... La neta pues vamos a desmenuzarlo bien el termino.

Un hackbot es un asistente. ¿Para que necesitas un asistente? No sé dime tú :))

Hay tipos de hackbot:

- Source code scanners
- Dynamic Testing
- Fuzzing Harnesses
- ETC..

Hay mucho sesgo como Mythos, XBOW, etc... Esas son compañias con recursos increibles (dinero) si eres pues codo cómo yo o no tienes el privilegio de invertir miles o millones de dolares, pues... hagamos nuestro hackbot (asistente) para lo que necesitemos realmente y hacer más **EFICIENTE** nuestro flujo de trabajo y justo enfoco la palabra **EFICIENTE** para poder realmente aprovechar la tool para que podamos descubrir más bugs y aprender en el camino :))

Bien ya entendimos que es un hackbot a grandes rasgos y ya entendimos que esto está powered by an **agent** y un agente es pues un empleado y puedes tener multiples empleados, ¿para que los quieres? - Esa es tu tarea, ejemplo: ¿recon? ¿encontrar vulnes? ¿reversing de binarios? ¿Overflows complejos?

> ¿DE QUE MANERA PUEDO HACER MÁS EFICIENTE MI FLUJO DE HACKING - APRENDIZAJE?

Esa es las preguntas que debes hacer antes de comprar una suscripción anual de claude max o lo que sea. Y ¿Por qué? porque talvez no necesitas ni IA para lo que quieres jajajajajaja.

Pero digamos que quieres experimentar pues ahí va.

Un hackbot se compone de una arquitectura mucho más compleja que solo darle skills a lo bastardo y MCP's para que haga el jale.

Voy a poner ejemplo de web y network porque es lo que más abarca el flujo de un hacker y donde más experiencia tengo... Lo siento prometo estudiar fuzzing de binarios para encontrar 0day's en chrome XD


### ¿POR QUÉ ALGUNOS FRAMEWORKS FALLAN?

Coño y esto es porque el tema de la AI está infestado sobre este tipo de cosas hermano. No soy hater pero a ver... ¿Quieres seguir tirando las herramientas magicas que encuentran vulnes mediocres y no entenderlas? Adelante, muchas raza esta forjada así y jala sin temas en los "mejores" equipos de seguridad. 

Pero no va a venir de mi orientarte a ese estilo de ¿¿hacking??.

Seguramente has escuchado:

- Artex
- RaptorX
- Strix
- NeuroSploit
- PentestGPT
- HexStrike AI
- Kali Pentest SKILL
- Vulnhuntr
- Nebula
- Son tantos que ya hasta se me olvidan sus nombres JAJAJAJ

### Frameworks de Agentes Autónomos

Estos son los que acaparan los titulares. El modelo planifica la evaluación, ejecuta las herramientas, lee los resultados e itera en un bucle hasta alcanzar un objetivo. Esta es la familia a la que pertenece **Raptor**.

### Puentes de Herramientas mediante MCP

Estos proyectos no incluyen su propio cerebro. En su lugar, exponen una gran biblioteca de herramientas de seguridad a través de un estándar llamado **Model Context Protocol (MCP)**. Apuntas tu propio asistente de IA, como Claude o un copiloto de programación, hacia el puente, y el modelo opera todo el arsenal.

Esto es lo más cercano a lo que puedes aplicar / construir. (HexStrike AI)

### Análisis de Código Impulsado por IA

Esta familia apunta el modelo hacia el código fuente en lugar de un objetivo en vivo. Es la misma idea que la capa de análisis de Raptor. El modelo rastrea cómo fluyen los datos a través de un programa para encontrar debilidades que un escáner de patrones simple pasaría por alto. Observa que esta familia ya está un paso más cerca de nuestra filosofía, porque codifica un método específico seguir los datos en lugar de simplemente ejecutarlo todo. (vulnhuntr)

### Copilotos y Asistentes de IA
Estos mantienen a un humano en el asiento del conductor. El modelo no actúa por sí solo: observa lo que estás haciendo y ofrece orientación y los siguientes pasos. (Nebula)


### Opinion que nadie pidio

Bueno muchas de esas cosas lo que hacen es tirar herramientas y payloads a lo bastardo JAJAJAJAJA, bueno en temas de opsec no se que tan bueno sea XD (Notese el sarcasmo). Tienen cierto conocimiento y pues pueden ser utiles, pero justo **es tirar herramientas y payloads a lo bastardo** y sino lo entiendes pues peor XD. Es como tirar el escaner de burp con esteroides basicamente... 

Y si bien pueden encontrar cosas algunas veces... Otras fallan o simplemente pues nop. Fuerza bruta sigue siendo fuerza bruta con IA o sin IA. 

Creeme las cosas que encuentran pues... No son tan chidas o tal vez soy un puto ¿try hard? no lo sé we solo te digo lo que veo y que la raza perra ve jajajajaja. No vas a encontrar ni entender nada chido hasta que hagas tu propia mierda. (Tools, payloads, etc...)

El tema con estos es que justo no es custom del todo entonces esa **creatividad** tuya como hacker pues... está limitada con estas cosas, tu secret sauce, el objetivo de esta nota es integrar la IA al flujo de trabajo para potenciarse como hacker. Aunque si estás leyendo esto completo, eres de los míos y vas muy bien :))

> No son del todo malos sino que espero que entiendas mi punto en solo tirarlos y ya.  Esperar pues el resultado es... ya sabes. 

O sea super chido que existan porque demuestra la potencia de la automatización y la IA, pero amplio y automático, no es lo mismo que profundo y efectivo. 

No SOY HATER entiendo que hay scope enormeee, y tiempos cortos, ahí justo es genial :))

El objetivo repito es integrar la IA al flujo de trabajo para potenciarse como hacker, crear nuestras skills enfocadas, metodología tangible y real mediante research profundo, entender estás herramientas y construir algo cool con esto.

### ARQUITECTURA - HACKBOTS, AGENTES, BOTS, HUMAN IN THE LOOP

Okay okay ya 10 mucho pedo... ¿CÓMO LO HAGO?

Acá voy a poner cómo usar la IA, o sea no es solo crear un hackbot y ya. Porque ya lo dije anteriormente muchas veces **NO NECESITAS UN AGENTE O UN HACKBOT**

## Human in the loop

Este tema rapido antes... ACTUALMENTE NINGUN HACKBOT ES AUTONOMO AL 100% ahuevo se requiere operación humana para: triage de esas vulnes, escalarlas, validarlas (porque pues luego hiperinfla resultados), contexto al agente y todo lo que vas a ver a continuación.

La magia está detras del hacker no de la IA sola, es un asistente que potencia tus poderes :))

Y si aprendes a como lo hace pues... no te haces dependiente y el día que no puedas usarlo sabras que fue lo que hizo y a lo mejor aprendiste algo que no sabías que se podía.

### BOT VS AGENTE AUTONOMO

Bot: Le pides cositas con tu prompt pero este bot tiene su **system prompt** (las instrucciones por default configuradas por quien creo el bot)

Agente Autonomo: Igual le pides cositas pero este tiene: acceso a herramientas (scripts, tu terminal, navegador, etc...) Básicamente similar al bot pero con esteroides porque le dejas operar tu PC.

> Supon que tienes un stack trace y te mamaste tus tokens pues sigues teniendo bots ahí que puedes usar para resolver esa duda o explicarte, no siempre tienes que atarte a tu hackbot. (Sigues teniendo google)

O sea no siempre necesitas un framework, puedes usar chit chat bots para poder seguir hackeando (que es lo que hago en su mayoría... ya sé maldito troglodita jajaja). Aunque justo pues tienen sus limites que ahora pondre que limites tiene la IA en hacking.


### Harness

Un **agent harness** (o arnés de agente) es **el software y la infraestructura de ejecución que envuelve a un modelo de lenguaje (LLM) para convertirlo en un agente capaz de hacer cosas en el mundo real**. 
Un modelo por sí solo (como Claude, DeepSeek o GPT) solo recibe texto y escupe texto. No puede abrir una terminal, leer archivos ni navegar por internet. El _harness_ es el programa que agarra ese texto y lo traduce en acciones reales. 


### Agentes y subagentes

Ya lo he explicado al principio son empleados supon que tienes un departamento de desarrollo de sitios web / programación. Imagina poner al dev full stack a hacer todo pues... Va a fallar más y solo se va a preocupar por entregar, pero que pasa cuando tienes personas que se especializan en ciertas áreas es decir: bases de datos, infraestructura, seguridad, etc... Pues esas áreas están mejor cubiertas a que tener una Infra, BD y seguridad amarradas a un clip. Esas personas que se dedican a eso se les conoce cómo **SUBAGENTES**

Imagen del god Json

![Agentes y subagentes](./img/Pasted%20image%2020261228172226.webp)

### Dale poderes y contexto no seas culero

Bien creo que el ejemplo del desarrollo estuvo cool, pero y cómo ¿hackers?. Exacto somos todologos mano, o sea pegarle desde un app web, hasta hackear un dron si se requiere. Base mi experiencia justo es saberle a todo, donde el punto principal es **SABER HACKEAR** si tu sabes hackear o sea la metodología de research y eso, puedes hackear lo que quieras y con IA aún más porque potencias tanto tu jornada de hacking, cómo de aprendizaje.

Si bien sabemos darle a todo lo que se mueva, hay personas que se desempeñan mejor en otras cosas, alguien es mejor en evasión, alguien es mejor en web, alguien es mejor en hardware. ¿Ya viste? esos son **tus agentes**. El **experto en recon**, el **experto en reversing**, el **experto en OSINT** (recon y osint no es lo mismo, van de la mano pero no es lo mismo), el **experto en SQLi**, el **experto en C2s e infra**, si bien todas esas deben ser habilidades que deben venir de fabrica como hacker justo, uno es mejor que otro y abarcar todo al 100% es muy complicado. Imagina que siempre encuentras problemas de control de acceso pues eso es lo más fino que tendrás y cuando quieras explotar un web cache poisoning que viste una ves pues... JAJAJAJAJ

> IMAGINA QUE TE DIGAN WE HACKEAME ESTE ACTIVE DIRECTORY, pero no tienes tools de nada. Yo sé que podrías porque somos hackers, la IA tambien, pero tal vez los resultados no sean tan buenos sin tu arsenal ¿Entendiste? DALE TOOLS

#### Tools

A esto me refiero con parte de los poderes, cómo quieres que la IA te hackee una web sino le das un proxy, cómo quieres que haga recon interno si solo usa nc.

Ejemplos, tal vez alucino. Dime tú ¿Puedes automatizar algo de lo que mencione o identificas algo complejo que puede ayudar?

| TOOL                   | EJEMPLO                                                                                                                                                                                                                                                                                                                    |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Shell                  | Aquí corre las herramientas de CLI                                                                                                                                                                                                                                                                                         |
| Navegador              | Analisis del sitio web sin tener el antibot presente (ya te enseñe un bypass ahorita ;) )                                                                                                                                                                                                                                  |
| Email                  | Ejecutar campañas de ¿phishing?, Inbox pivoting?                                                                                                                                                                                                                                                                           |
| Mensajes               | C2 mediante plataformas de chat (discord, slack)                                                                                                                                                                                                                                                                           |
| Analisis de imagenes   | Sacar creds de imagenes, Screenshots que olvidaste tomar                                                                                                                                                                                                                                                                   |
| Documentos             | Metadata? Información sensible dentro de los docs?                                                                                                                                                                                                                                                                         |
| Audio                  | Transcribir el audio para OSINT? Dijeron creds en la conversación?                                                                                                                                                                                                                                                         |
| SQL / NOSQL            | Dumpear BDs?                                                                                                                                                                                                                                                                                                               |
| Mouse y teclado        | Automatizar ¿No sé? Usa tu imaginación - Una pista thick clients, TPVs, Kiosk breakout?                                                                                                                                                                                                                                    |
| Herramientas de progra | Generar payloads, generar exploits, tools o artefactos que vayas necesitando                                                                                                                                                                                                                                               |
| APIs externas          | ¿Cuanto tiempo te tardas buscando en **shodan**, **censys**?                                                                                                                                                                                                                                                               |
| Calendario             | Mames pues quiero que me organice una llamada o que... No seas wey, ¿hay ataques programados porque esa es la ventana de ejecución o solo a esa hora sirve ese servicio? ¿El servicio abre una oferta en cierto periodo de tiempo?¿Vulnes en black friday, hacer recon ahí por nuevas funcionalidades? - PROGRAMAR ATAQUES |
| Proxy                  | Burp, caido, etc... Puedes analizar ese trafico que capturo? Puedes mandar a replay o repeater peticiones validas base al recon que hiciste para explotar manualmente?                                                                                                                                                     |

> Hay más cosas que puedes imaginar **IDENTIFICA TU NECESIDAD**. 

#### Otros poderes

Es un flujo que ando puliendo pero conforme lo entiendo es:

- Varios agentes a la vez pueden realizar tareas simultaneas (no sé ve el gastadero de tokens y prueba)
- La carrera del agente: Recon agent -> Exploitation Agent -> Reporting agent
- Memoria: Donde guardas tus resultados y como los guardas para no saturar al agente.

### Agente y arquitectura

Baisicamente es: Inputs -> Core del agente -> Capacidades (poderes)

![Agente y arquitectura](./img/Pasted%20image%2020261228180452.webp)


- **Inputs**: Cli, Contexto (System prompr .md), Skills
- Core del agente: Modelo y el orquestador
- Sub-agentes: Mini agentes que pueden usar las tools /poderes (tambien el core del agente lo puede hacer)
- Capacidades (Aquí va el subagente y los poderes / tools)






