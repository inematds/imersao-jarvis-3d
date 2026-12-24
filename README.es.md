# Imersão Jarvis 3D

[![Imersão Jarvis 3D](guia/assets/banner-es.jpg)](https://inematds.github.io/imersao-jarvis-3d/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Imersão Jarvis 3D es un evento gratis que se abre en el navegador. Está pensado para quienes usan IA todos los días y quieren tener un asistente propio, llamado Jarvis en este caso. Recorres 6 etapas en un hangar, un espacio virtual en 3D. Cada etapa incluye un video o material, una tarea y una señal clara de que está completa. El recorrido te lleva a un asistente que te recuerda y pide tu OK antes de realizar una acción de riesgo. Puedes visitar el evento desde una computadora o un celular, pero las tareas de configuración se hacen en la computadora. El evento y los videos están en portugués.

- **Entrar al evento:** https://eventos.inema.club/imersao-jarvis-3d/ (en portugués)
- **Cómo se hizo:** https://eventos.inema.club/imersao-jarvis-3d/processo/ (en portugués)
- **🎬 Video:** https://www.youtube.com/watch?v=zH75hEE2pzE (en portugués)

## 📖 Guía de uso

Guía completa: **https://inematds.github.io/imersao-jarvis-3d/guia/es/**

## ¿Quieres convertir una página tuya en un lugar así?

Abre Claude Code o Codex en la carpeta de tu proyecto y pega esta solicitud:

```text
Lee el proyecto "Imersão Jarvis 3D" en https://github.com/inematds/imersao-jarvis-3d (empieza por el README) y revisa el proceso en https://eventos.inema.club/imersao-jarvis-3d/processo/.
Usa ese proyecto solo como referencia. Después revisa mi página en este proyecto y respóndeme en español sencillo:
1. ¿Qué partes podrían convertirse en etapas, cada una con material, una tarea y una señal clara de que está "lista"?
2. ¿Qué vería avanzar la persona en cada etapa?
3. ¿Vale la pena hacerlo en 3D o basta con una versión sin 3D?
Todavía no cambies nada. Muéstrame el plan y espera a que te diga que sí.
```

## Cuánto cuesta

El evento, los cursos y las guías son gratis, y la visita no gasta IA. Para crear tu Jarvis, usas una IA gratis en tu computadora, una suscripción tuya o una IA de pago en la nube. La etapa de voz pide una computadora potente. Consulta los precios en el sitio oficial.

- **🧠 IA:** Con tu suscripción, Codex o Claude Code te ayuda a crear la voz y analiza tu página. Eso gasta el límite del plan.
- **⚙️ Programa, sin IA:** El hangar 3D, el robot y tu progreso funcionan en el navegador, sin gastar IA. Ollama ejecuta la IA en tu computadora, sin cobro por uso.
- **🔌 Servicio externo:** Los videos se abren en YouTube, sin costo. En la etapa 2, la IA en la nube es opcional y de pago. La visita no pide clave de API.

## Qué incluye el kit

Este kit te ayuda a seguir, paso a paso, el camino hasta un asistente de IA propio y a ver cómo se hizo el evento en 3D, para adaptar la idea a una página tuya. Para eso, recibes lo siguiente:

**El evento**

- **[Hangar en 3D](src/mundo.js)**: muestra un galpón virtual con 6 escenarios, por donde te mueves con teclado, mouse o pantalla táctil.
- **[Robot que se completa](src/robo.js)**: encaja una o dos piezas con cada etapa que marcas como lista, hasta completar las 8.
- **[Programa de las 6 etapas](conteudo/evento.json)**: reúne lo que ganas, los cursos y guías, la tarea y la señal de que está lista de cada etapa; cuatro de ellas tienen video en el escenario.
- **[Agenda y modo sin 3D](src/interface.js)**: lista las etapas listas y las pendientes, y abre el mismo programa en una página común si el 3D falla.
- **[Progreso guardado](src/progresso.js)**: guarda tu nombre y las etapas listas en tu navegador, para que continúes después en el mismo dispositivo.

**Lo que viene incluido**

- **[Página de cómo se hizo](processo/index.html)**: muestra la línea de tiempo de la creación, con tiempo, costo equivalente, imágenes y lo que salió mal.
- **[Briefing del proyecto (en portugués)](processo/BRIEFING.md)**: describe lo que el evento debe tener y lo que no puede tener, y sirve de modelo para el tuyo.
- **[8 pedidos hechos a la IA](processo/prompts)**: trae los textos usados para crear el programa, el hangar, los ajustes y el video en la pantalla gigante.
- **[Revisiones con imágenes](processo/revisoes)**: registra lo que se aprobó, lo que se rechazó y cómo se veía la pantalla en varias fases de la creación.
- **[Guion de las locuciones (en portugués)](conteudo/roteiro.md)**: trae la locución de cada escenario e indica de qué parte de la página original salió.
- **[Verificador del programa](tools/validar_conteudo.py)**: compara etapas, piezas y enlaces con la página original y señala los errores. Usa Python y sirve solo para este evento.
- **[Programas de apoyo](tools)**: abren el evento en tu red, envían un pedido a Codex y suman tiempo y costo. Requieren Python; el envío, también Linux.

---

## Instalación técnica

El evento es un sitio estático, sin etapa de compilación. Necesitas Python 3 para servir los archivos y un navegador con WebGL para el modo 3D. Si no hay WebGL, el evento se abre en el modo sin 3D.

```bash
git clone https://github.com/inematds/imersao-jarvis-3d.git
cd imersao-jarvis-3d
python3 -m http.server 8791
```

Después, abre `http://localhost:8791/`.

Para abrirlo en otros dispositivos de la red, usa el servidor que sirve solo los archivos públicos:

```bash
python3 tools/servir.py <ip-da-maquina> 8791
```

### Archivos

| Ruta | Qué contiene |
|---|---|
| `index.html`, `src/` | El evento: interfaz, mundo 3D, robot, controles y progreso |
| `conteudo/evento.json` | La programación: escenarios, piezas, materiales y textos |
| `fonte/` | La página de origen, única fuente del contenido |
| `vendor/three/` | Three.js, sin CDN |
| `processo/` | La página "Cómo se hizo", con solicitudes, respuestas, revisiones y capturas |
| `tools/` | Validador, servidor local y ejecución de las rondas |
| `guia/` | Esta guía en portugués, inglés y español |

### Pruebas

```bash
python3 tools/validar_conteudo.py
for f in src/*.js; do node --check "$f"; done
```

### Costo

`tools/resumir_rodada.py` registra el tiempo, los tokens y el costo equivalente de cada ronda en `processo/dados.json`. El uso real es mediante la suscripción de Codex, sin clave de API.

## El proceso, de principio a fin

| Paso | Qué sucede | Comando | Quién lo hace |
|---|---|---|---|
| 1 | Copiar la página de origen, los logos y Three.js | `fonte/`, `marca/`, `vendor/` | 🧠 sesión con Nei |
| 2 | Escribir el brief, las reglas y el validador | `processo/BRIEFING.md`, `tools/validar_conteudo.py` | 🧠 sesión con Nei |
| 3 | Crear la programación | `tools/rodar_codex.sh processo/prompts/01-conteudo.md` | 🤖 Codex Astra medio |
| 4 | Revisar la programación con la fuente | `python3 tools/validar_conteudo.py` | ⚙️ script |
| 5 | Construir el hangar 3D y el modo sin 3D | `tools/rodar_codex.sh processo/prompts/02-mundo.md` | 🤖 Codex Astra medio |
| 6 | Probar en el navegador y anotar las correcciones | navegador + `processo/revisoes/` | 🧠 sesión con Nei |
| 7 | Aplicar las correcciones | `tools/rodar_codex.sh processo/prompts/03-correcoes.md` | 🤖 Codex Astra medio |
| 8 | Dar los últimos detalles al robot, la luz y los escenarios | `tools/rodar_codex.sh processo/prompts/04-acabamento.md` | 🤖 Codex Astra medio |
| 8b | Corregir el robot inicial y los encuadres | `tools/rodar_codex.sh processo/prompts/04b-ajustes.md` | 🤖 Codex Astra medio |
| 9 | Crear la página "Cómo se hizo" | `tools/rodar_codex.sh processo/prompts/05-processo.md` | 🤖 Codex Astra medio |
| 9b | Reproducir el video en la pantalla del escenario | `tools/rodar_codex.sh processo/prompts/06-video-no-telao.md` | 🤖 Codex Astra medio |
| 10 | Revisión final y aprobación de Nei | `python3 -m http.server 8791` | 🧠 sesión con Nei |
| 11 | Publicar el evento en `eventos.inema.club` | `deploy/publicar.sh`, en el proyecto `eventos-inema-club` | ⚙️ script |
| 12 | Escribir la guía y traducirla al inglés y al español | `guia/`, `inema-traduz` | 🧠 sesión con Nei |
| 13 | Publicar la guía y dirigir el portal hacia ella | `git push` + skill `atualiza-portal` | 🧠 sesión con Nei |
