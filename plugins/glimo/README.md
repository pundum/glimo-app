# Glimo for Claude

Your Glimo characters show what Claude is doing, also when it works in the cloud, where the
desktop app cannot see it: working, waiting for you, stuck or done.

## Set it up

1. Add this plugin to your Claude account. In Claude Code, one line does it:

   ```
   /plugin install glimo --marketplace pundum/glimo-app
   ```

2. Connect Glimo from the plugin's page, sign in with Google and press Allow.
3. Start a new task. The ones that were already open do not load it.

To see the characters on your screen you need the
[Glimo app for Windows](https://glimo.glimo-edge.workers.dev/download), beta 15 or later, signed in
with the same account.

## Try it

- Start a Claude Code task in the cloud: your character works while Claude does, calls you when it
  asks something and celebrates when it is done. You do not have to ask for anything.
- "Tell Glimo that you are preparing the release and it is 40% done."
- "Ask me through Glimo whether to publish the notes, with a yes and a no, and collect my answer."
- "What is on my Glimo vitrina right now?"

## What it runs and what it sends

It has no code of its own: one connector and a few hooks that call it. They run when you send a
message, when Claude asks you something or needs a permission, and when it finishes or fails.

Each one sends, to `https://glimo.glimo-edge.workers.dev/mcp` and nowhere else:

- the state: working, waiting, blocked or done, with its reason from a fixed list;
- the id of the session, to tell one task from another;
- the name "Claude".

Never your messages, Claude's answers, file names or commands. The hooks add nothing to the
conversation, so they use no tokens. The connector also offers Claude three tools
(`glimo_status`, `glimo_action` and `glimo_vitrina`): with those, Claude sends what you ask it to
tell Glimo, and only then.

Your account holds only an id from Google, never your email or your name. What the characters show
is deleted after seven days without news. Everything is in the [privacy page](https://glimo.glimo-edge.workers.dev/privacy).

## If something is off

- Nothing moves: check that Glimo says "Connected" on the plugin's page, and start a new task.
- It asks you to connect again: permission ends after 90 days without use. Press Connect.
- The character is not on your screen: open the Glimo app and check that you are signed in with the
  same account.

To stop, remove the plugin. To delete everything, sign in at <https://glimo.glimo-edge.workers.dev/login> and delete your account.
Questions and problems: <https://github.com/pundum/glimo-app/issues>.

---

Tus personajes de Glimo muestran lo que hace Claude, también cuando trabaja en la nube. Agrega el
plugin, conecta Glimo desde su página, entra con Google y toca Permitir. Solo envía el estado y el
número de la sesión, nunca lo que escribes. Privacidad: <https://glimo.glimo-edge.workers.dev/es/privacy>.
