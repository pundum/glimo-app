# Glimo for your desktop (beta)

Your AI, as a living character on your screen. It tells you when it is done or needs you,
calls you when you are away, takes a little walk now and then and dozes off when nothing happens.

**Beta.** For now it works on **Windows**, with **Claude Code** and **Codex**. Each AI gets its
own character on the screen.

## Install

1. Download `Glimo-Setup-0.1.0-beta.12.exe` from the [latest release](../../releases/latest).
2. Open it. Windows may say "Windows protected your PC" because the installer is not signed yet:
   choose "More info", then "Run anyway".
3. Glimo opens and asks one thing: click **Connect with Claude Code**.
4. Restart Claude Code. That is all: the character shows what Claude Code is doing in any project.

## Codex too

1. Open the Glimo window (click Glimo's icon, next to the clock) and turn on **Codex**.
2. The first time, Codex asks you to trust Glimo's hooks: accept them in Codex.
3. Codex gets its own character. It shows up as soon as you open Codex, and it also shows how
   much of your Codex plan is left.

In the Glimo window, **On the screen** only hides a character: its AI stays connected. The
switch next to each AI's name connects or disconnects it.

## Claude in the cloud (optional)

From beta 15 on. The app sees what happens on your computer. For Claude's tasks in the cloud there is a plugin:
in Claude Code, `/plugin install glimo --marketplace pundum/glimo-app`, and then connect Glimo
with your Google account. What it sends is in [its page](plugins/glimo/README.md).

## Updates

From beta 12 on, Glimo updates itself: when there is a new version your character asks you, and
only if you say yes it downloads and installs it. To know, it asks GitHub which version is the
latest; you can turn that off in Settings.

## Your privacy

Without the plugin above, what you do with your AI never leaves your computer. To connect an AI, Glimo adds a few hooks to its personal
settings; only the moment and the kind of tool travel, never your prompts, files or answers.
Disconnect any time from the Glimo window or from Glimo's icon, next to the clock.

---

# Glimo para tu escritorio (beta)

Tu IA, como un personaje vivo en tu pantalla. Te avisa cuando termina o te necesita,
te llama si no estás, da un paseíto de vez en cuando y se duerme si no pasa nada.

**Beta.** Por ahora funciona en **Windows**, con **Claude Code** y **Codex**. Cada IA tiene su
propio personaje en pantalla.

## Instalar

1. Descarga `Glimo-Setup-0.1.0-beta.12.exe` de la [última versión](../../releases/latest).
2. Ábrelo. Windows puede decir "Windows protegió su PC" porque el instalador aún no está firmado:
   elige "Más información" y luego "Ejecutar de todas formas".
3. Glimo se abre y te pide una sola cosa: haz clic en **Conectar con Claude Code**.
4. Reinicia Claude Code. Eso es todo: el personaje muestra lo que hace Claude Code en cualquier proyecto.

## También Codex

1. Abre la ventana de Glimo (clic en el ícono de Glimo, junto al reloj) y enciende **Codex**.
2. La primera vez, Codex te pide confiar en los avisos de Glimo: acéptalos en Codex.
3. Codex tiene su propio personaje. Aparece en cuanto abres Codex, y también muestra cuánto te
   queda de tu plan de Codex.

En la ventana de Glimo, **En pantalla** solo esconde un personaje: su IA sigue conectada. El
interruptor junto al nombre de cada IA la conecta o la desconecta.

## Claude en la nube (opcional)

Desde la beta 15. La app ve lo que pasa en tu computador. Para las tareas de Claude en la nube hay un plugin:
en Claude Code, `/plugin install glimo --marketplace pundum/glimo-app`, y luego conecta Glimo
con tu cuenta de Google. Lo que envía está en [su página](plugins/glimo/README.md).

## Actualizaciones

Desde la beta 12, Glimo se actualiza solo: cuando hay una versión nueva tu personaje te pregunta, y
solo si le dices que sí la baja y la instala. Para saberlo le pregunta a GitHub cuál es la última
versión; puedes apagarlo en Ajustes.

## Tu privacidad

Sin el plugin de arriba, lo que haces con tu IA nunca sale de tu computador. Para conectar una IA, Glimo agrega unos avisos a su configuración
personal; solo viaja el momento y el tipo de herramienta, nunca tus mensajes, archivos ni
respuestas. Puedes desconectarla cuando quieras desde la ventana de Glimo o desde el ícono de
Glimo, junto al reloj.
