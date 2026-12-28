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

![[Pasted image 20261228140436.png]]

Eso es el GUI (Graphical User Interface): interfaz web o de escritorio con pestañas, visores de archivos, árboles de proyecto, previsualizaciones y controles visuales. 

Y esto es el TUI (Interfaz de Texto Interactiva): una app dentro de la terminal con zonas/paneles, bucles de herramientas, diffs y aprobaciones en tiempo real (el modo interactivo por defecto de Claude Code).

![[Pasted image 20261228140749.png]]

Lo menciono porque vas a ver articulos o PoCs o cosillas que digan en tu TUI haz esto basicamente es esa madre :))


### Tools a ocupar 

Esta nota la voy a ir actualizando conforme voy probando cosas no es definitiva pero pues para que te des una idea. Voy a ir probando porque banda usa multiples modelos y así y el punto tambien es no quedar en la ruina XD. Soy fan de lo que es gratis sabes.

- Algun TUI o GUI que permita soportar las skills que construyas. (Ya sea Claude code, Codex, Opencode, etc...) 
- Un orquestador: **es el agente "cerebro" que recibe una tarea compleja, la divide en subtareas, las delega a subagentes especialistas y consolida sus resultados**.
- Tu arsenal (tus tools que ya usas we, nmap, un proxy, yo que sé)

### Entremos en detalles...

Haz escuchado "framework", "Hackbot" y todas esas palabras, pero no sabes que pedo... No te preocupes yo tampoco la cachaba y de hecho hasta me hartaba porque todo munco está sobre de eso, por eso esta nota porque en lugar de mandarlo por un tubo es implementarlo cómo un hacker manual. Mi objetivo no es construir o instruirte a hacer el framework que hackea solo y te hace millonario 24/7 porque pues... nop, siento y pues soy pendejo tal vez que es una quemadera de dinero, muchisimos falsos positivos, un opsec terrible y ruido por doquier.

El punto es integrarla como habilidad (sin hacerte dependiente de ella porque pues... paranoia, he visto yo robot y no acaba bien LOL)



