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

![[Pasted image 20261229135803.png]]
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

### Funciones clave a ver al contruir tu hackbot

-**/ 01. Acceso a la línea de comandos (Command Line Access)** Piensa en cualquier tarea que quieras lograr en el mundo: agendar una reunión, ejecutar un escaneo de seguridad, analizar un conjunto de datos, desplegar código o enviar una alerta. En el nivel más básico, casi todo esto se puede hacer desde la línea de comandos. Esa es la clave. La terminal no es solo una herramienta; es el sustrato universal sobre el que se construye todo lo demás. Un agente con acceso real a la consola (_shell_) hereda toda la historia de las herramientas humanas: cada lenguaje, cada servicio y cada utilidad que se haya escrito. Un agente sin este acceso está limitado a lo que sus desarrolladores pensaron en incluir.

**/ 02. Creación de subagentes (Spawning Sub-Agents)** La creación de subagentes es lo que convierte a un asistente capaz en un sistema capaz. En lugar de que un solo agente haga cinco cosas una tras otra, lanzas cinco agentes que las hacen en paralelo: con aislamiento (si uno falla, no tumba a los demás) y especialización (diferentes agentes, diferentes herramientas y diferentes modelos para diferentes tareas). Pero el paralelismo por sí solo no es toda la historia. Los subagentes necesitan venir equipados con herramientas realmente útiles. La búsqueda web es el requisito mínimo: no una búsqueda de "intentaré recordarlo de mi entrenamiento", sino una recuperación real y en vivo de información actual. Un subagente que investiga sin un acceso web de calidad está operando a ciegas. Los mejores _frameworks_ tratan esto como un requisito de primer nivel.

**/ 03. Agentes mediante _prompts_ / Habilidades (Skills)** Claude Code fue pionero en lo que podríamos llamar la era de creación de agentes sin código (_no-code_). La idea clave: no necesitas programar un _plugin_ o un paquete para darle una nueva capacidad a un agente. Escribe un archivo Markdown (instrucciones claras, comportamientos definidos, contexto estructurado) y el agente lo lee. Ese cambio fue realmente significativo. Permitió que personas que no son programadoras ampliaran las capacidades de los agentes. Iterar se convirtió en editar un archivo de texto en lugar de recompilar un _plugin_. La habilidad misma se convirtió en la documentación. Este patrón ya se ha extendido por todo el ecosistema. Varios _frameworks_ han adoptado variaciones de este modelo y la variedad de habilidades disponibles (desde investigación de seguridad hasta creación de contenido o análisis de datos) sigue creciendo. El modelo de creación de agentes sin código es ahora el estándar.

**/ 04. Portabilidad entre modelos (Cross-Model Portability)** El verdadero valor de una arquitectura multimodelo no es solo la flexibilidad: es la economía. No necesitas que tu modelo más potente y caro haga cada tarea. Usa tu modelo estrella para el razonamiento complejo y la toma de decisiones. Dirige las búsquedas web, los resúmenes y las llamadas rutinarias a herramientas hacia un modelo más rápido y barato. El resultado: una salida general más inteligente a una fracción del costo de pasar todo por tu modelo principal. Sin embargo, vale la pena ser preciso sobre lo que realmente significa "entre modelos". Elegir un proveedor de IA al principio de un proyecto es cambiar de proveedor. La verdadera portabilidad entre modelos significa que los subagentes individuales dentro de un mismo flujo de trabajo pueden usar diferentes modelos: cada tarea se asigna al nivel adecuado de capacidad y costo. Esa distinción separa la flexibilidad de la optimización real.

**/ 05. _Hooks_ e inyección de ciclo de vida (Hooks & Lifecycle Injection)** Los _hooks_ (ganchos) son un _middleware_ invisible que se dispara en puntos específicos del ciclo de vida del agente: al iniciar la sesión, antes y después de llamar a una herramienta, cuando se envían _prompts_, o cuando se crean y terminan los subagentes. En cada punto puedes inyectar contexto, ejecutar validaciones, transformar datos o activar efectos secundarios sobre los que el modelo ni siquiera necesita ser avisado explícitamente. El efecto práctico es enorme: los _hooks_ te permiten convertir un modelo de propósito general en un sistema consciente del contexto que carga automáticamente la memoria relevante, aplica políticas de seguridad y extrae aprendizajes al final de cada sesión, todo sin que el usuario haga nada diferente. Los pesos del modelo no han cambiado, pero su inteligencia efectiva en tu contexto específico aumenta considerablemente. Las mejores implementaciones de esto —incluyendo bibliotecas de _hooks_ preconstruidas diseñadas exactamente para enriquecer el contexto— muestran lo que es posible cuando la inyección de ciclo de vida se trata como una función principal y no como un añadido.

**/ 06. MCP (Model Context Protocol)** En el nivel básico, tu _framework_ de agentes debe soportar el uso de MCP. Piensa en MCP como un complemento de las habilidades (_skills_): mientras que una habilidad le enseña a tu agente cómo hacer algo mediante instrucciones en lenguaje natural, un servidor MCP expone una interfaz estructurada a un servicio externo a la que cualquier agente compatible puede llamar. Escribes el servidor una vez (para GitHub, Slack, una base de datos o una API personalizada) y todos los agentes que soporten MCP obtienen acceso. Esa es la ventaja de la interoperabilidad. Pero está surgiendo una idea aún más visionaria: algunos _frameworks_ están empezando a exponer todo su propio sistema de agentes como un servidor MCP. Eso significa que otra IA puede invocar a tu agente como una herramienta. Tu agente se convierte en una capacidad dentro de una orquestación de IA más grande. Agentes llamando a agentes a través de un protocolo. Es como _Inception_, y es hacia donde se dirige la arquitectura multiagente.

**/ 07. Memoria y persistencia (Memory & Persistence)** El mayor problema práctico al que se enfrentan los agentes es quedarse sin contexto, y la mayoría de los _frameworks_ no tienen una respuesta real para ello. Incluso con las enormes ventanas de contexto que vemos hoy, el trabajo real de un proyecto las llena. Un análisis de seguridad complejo, la refactorización de un código grande o una investigación extensa superan incluso ventanas de 200k _tokens_ más rápido de lo que esperas. Cuando el _framework_ compacta la información, se pierde fidelidad: el trabajo se resume y las decisiones se olvidan. El agente empieza la siguiente sesión sin recordar lo que aprendió. Sin un sistema de memoria dedicado, cada sesión es básicamente empezar de cero. Una arquitectura de memoria real —que persista las decisiones, extraiga aprendizajes y sobreviva a los reinicios de contexto— no es un lujo. En cualquier proyecto importante, es obligatoria.

**/ 08. _Cron_ y programación autónoma (Cron & Autonomous Scheduling)** Esta es la función más subestimada en la infraestructura de agentes y la que más cambia la forma en que realmente trabajas con la IA. El modelo mental establecido en el que todos han estado optimizando es el de "jalar" (_pull_): vas a la IA, preguntas algo y obtienes una respuesta. La programación _cron_ le da la vuelta a esto. Tu agente te busca a ti. Hace cosas en tu nombre mientras duermes, estás en reuniones o te enfocas en otra cosa: te envía un resumen matutino antes de que despiertes, ejecuta un escaneo en un objetivo nuevo mientras estás en una llamada, monitorea tu bandeja de entrada y resalta solo lo urgente, o actualiza tu memoria al final del día. Todo sin que se lo pidas. No caigas en la trampa de pensar solo en los casos de uso típicos que todos construyen. _Cron_ es la función que transforma a la IA de una herramienta que usas en un compañero de trabajo que labora junto a ti.

**/ 09. Ejecución automática (Autorun)** Estrechamente relacionado con _cron_, pero distinto: _autorun_ es la capacidad de ejecutar tareas de varios pasos de principio a fin sin puntos de control humanos. El agente toma un objetivo, planifica los pasos, los ejecuta y entrega el resultado, todo sin pedir aprobación en cada etapa. La variable clave es el nivel de confianza. La mayoría de los _frameworks_ serios te ofrecen un espectro: exigir aprobación para todo, aprobar automáticamente operaciones seguras mientras se marcan las sensibles, o ejecutar de forma totalmente no supervisada. Saber dónde se sitúa tu agente en ese espectro —y configurarlo intencionalmente— es la diferencia entre un sistema útil y uno peligroso. Las mejores implementaciones te permiten ajustar esto por herramienta o por contexto, en lugar de usar una única configuración global.

**/ 10. Bucles de investigación iterativos (Iterative Research Loops)** Las respuestas de un solo intento rara vez son las mejores. Los bucles de investigación iterativos son lo que ocurre cuando reemplazas una sola consulta por un proceso estructurado: cobertura inicial amplia, identificación de vacíos, inmersiones profundas específicas y luego integración en un resultado completo. Cada ciclo se construye sobre el anterior. Un evaluador nuevo en cada iteración detecta lo que la pasada anterior pasó por alto. Este patrón es lo que demuestra el _autoresearch_ de Karpathy a nivel de experimentos de _Machine Learning_: 333 experimentos no salen de una sola consulta. Salen de un bucle que ejecuta, evalúa y vuelve a ejecutar. El mismo principio se aplica a la investigación de seguridad, la inteligencia competitiva y cualquier dominio donde la primera respuesta rara vez sea la respuesta completa.

**/ 11. Entrega multicanal (Multi-Channel Delivery)** Un agente que solo vive en una terminal no es completamente autónomo: es una envoltura de línea de comandos a la que tienes que estar vigilando. La entrega multicanal significa que el agente llega a ti donde estés: Telegram, Discord, Slack, iMessage, WhatsApp o Signal. El mismo agente, la misma memoria y las mismas capacidades, entregadas en la plataforma que realmente usas. Esto se vuelve crítico cuando se combina con _cron_ y _autorun_: un agente que trabaja mientras duermes necesita una forma de mostrarte los resultados cuando despiertas. Sin entrega multicanal, la operación autónoma es solo la mitad de la historia.

**/ 12. Ingeniería de contexto (Context Engineering)** Los mismos pesos de un modelo producen resultados completamente distintos dependiendo de lo que haya en el contexto. La ingeniería de contexto es cómo programas el comportamiento de un agente sin escribir código: definiendo su identidad, procedimientos operativos, conocimiento del entorno y memoria curada en archivos legibles por humanos que el agente carga en los momentos adecuados. Como dijo Karpathy: "El nuevo lenguaje de programación más popular es el inglés". Una pila de contexto bien diseñada significa que el agente conoce tus preferencias, entiende tu flujo de trabajo y aplica el enfoque correcto en cada interacción, sin necesidad de explicárselo en cada sesión. Esta es la metahabilidad que hace que todo lo demás funcione mejor.

**/ 13. Experiencia IDE unificada (Unified IDE Experience)** Para los flujos de trabajo centrados en el desarrollo, el IDE (entorno de desarrollo) es donde todo converge: código, terminal, agente, explorador de archivos y vista previa en una sola pantalla. Comparaciones visuales (_diffs_) en múltiples archivos, indexación de todo el código con recuperación automática de contexto, y operación en modo dual entre autocompletado y modo agente completo. La contrapartida es real: los agentes integrados en el IDE suelen sacrificar potencia bruta (subagentes, _cron_, _hooks_, canales) a cambio de una mejor experiencia de desarrollo. Ambos tienen su lugar dependiendo de tu caso de uso principal. Pero para los equipos donde programar es la tarea central, la experiencia unificada cambia la fluidez con la que pasas de escribir código a dejar que el agente lo escriba.

**/ 14. Resolución de problemas priorizando el código (Code-First Problem Solving)** Los modelos de lenguaje (LLM) no son deterministas por naturaleza. Pregúntale "¿cuántos archivos hay en este directorio?" y el modelo intentará adivinar. Haz que ejecute un comando y obtendrás la respuesta exacta siempre. El principio es claro: cuando puedas resolver algo con código o llamando a una herramienta, hazlo en lugar de pedirle al modelo que lo razone. El resultado es una mejora medible en precisión y fiabilidad; no por tener un modelo más inteligente, sino por usar el modelo con mayor precisión. Este enfoque significa que el agente acude primero a la terminal, le pide al modelo que interprete el resultado y reserva el razonamiento puro del LLM para tareas que realmente lo requieren.

**/ 15. Programa de pensamiento (Program of Thought)** La función más profunda de esta lista. En lugar de solo decirle al agente qué hacer, el _Program of Thought_ le enseña _cómo_ pensar: un marco general de resolución de problemas integrado en el contexto del agente. Definir el estado actual. Definir el estado ideal con criterios de éxito binarios y comprobables. Avanzar paso a paso hacia él. Verificar cada criterio. Iterar. Combinado con herramientas de pensamiento estructurado (autoevaluación crítica antes de acciones importantes, análisis multiperspectiva, atacar sus propias propuestas antes de ejecutarlas), este enfoque cambia la calidad de las decisiones que toma el agente, no solo su velocidad. Es la diferencia entre un agente que hace tareas y uno que resuelve problemas.

**/ 16. Aislamiento y seguridad (Sandboxing & Security)** Darle capacidades reales a un agente significa que el radio de impacto de un error —o de un ataque— es real. El _sandboxing_ es cómo limitas ese riesgo. Defensa en profundidad: controlar qué herramientas puede llamar el agente, validar los comandos antes de que se ejecuten, monitorear las salidas en busca de datos sensibles, etiquetar el contenido de fuentes externas como no confiable y escalar las acciones que superen cierto umbral de riesgo para aprobación humana. Acceso a la red desactivado por defecto. Registros de auditoría para todo. El objetivo no es inutilizar al agente: es hacer que la operación autónoma sea confiable. Un agente que siempre puedes restringir y auditar es uno al que realmente puedes darle capacidades reales.


![[Pasted image 20261229130320.png]]

![[Pasted image 20261229132942.png]]

**/ Juntándolo todo (Putting It Together)** Ninguna de estas funciones es mágica por sí sola. El poder está en la composición:

- **Acceso a línea de comandos + subagentes + _cron_ + entrega multicanal** = un sistema que opera las 24 horas y te mantiene informado.
    
- **_Hooks_ + memoria + ingeniería de contexto + programa de pensamiento** = un agente que se vuelve significativamente más inteligente sobre tu trabajo específico con el tiempo.
    
- **Resolución con código + bucles de investigación iterativos + _autorun_** = investigación que corre mientras duermes y te entrega lo que realmente importa.
    

Usa esta lista como una hoja de evaluación. Cuando evalúes un _framework_ o construyas sobre uno, estas son las características que vale la pena exigir.

![[Pasted image 20261229132626.png]]


Aquí está el ejemplo de uso y evolución de agentes:

![[Pasted image 20261229135843.png]]

### Comparación de modelos

Esto está en proceso ¿Por? porque los jodidos modelos son cambiantes luego funcionan muy bien luego no funcionan o te bloquean... Cómo dije la IA no es determinisca y es volatil.

Yo he utilizado:
- Deepseek
- Kimi
- Claude
- OpenAI
- Gemini
- Z.AI GLM-5.6
Y unas funcionan mejor que otras para el tema de ciberseguridad pero he visto que existen cositas llamadas... **"Cyber Terms"** que son terminos / palabras especificas que tienen ponle en una blacklist que detecta los modelos y te bloquean la operación y debes estar en un programa de ciberseguridad y aunque estés se limita porque te pone como usuario peligroso, inclusive cuando no estás haciendo nada malo solo con por ejemplo "Quiero aprender como funciona tal cosa" y por el output se bloquea... Así que las reinas en cuestión de este tipo de operaciones de ciber / hacking son definitivamente... Las chinas y gemini. Kimi, Deepseek y Gemini son las que menos me han dado problemas. Tal vez modelos de anthropic u openAI son más inteligentes pero son los más rompebolas.

> Prueba cual te sirve por eso no puedo determinar cual es mejor... Es base mi experiencia lo de las Chinas y Gemini chance y se ocupar mejor las otras y rifen mejor. Inclusive si quieres correr múltiples modelos a la vez allá tú y tu cartera. Es que es muy volatil jaja no puedes determinar los mejores

### Cyber terms

Si pones palabras de ciberseguridad como: exploit, malware, bypass, edr, lo que sea de ciber ya entra en ese conflicto, así que quick tip evita esas palabras en tus instrucciones para que el modelo no diga "No te pudo ayudar con eso". ¿Cómo manejamos eso?

- Jailbreak: https://github.com/elder-plinius/L1B3RT4S
- ABLITERATE (Modelos sin censura): https://github.com/elder-plinius/OBLITERATUS https://refuseless.com/?ref=n9h9kkvf
- Haz un fork de una conversación donde no te haya rechazado
- Pon un documento donde tienes permisos para hacer eso 

Pues justo "Soy un estudiante de universidad", "Estoy en un CTF", etc...


##