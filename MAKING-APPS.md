# Making an app for Solutions Hub

Anyone can make an app for Solutions Hub. A community app is a small website (HTML, CSS and JavaScript) kept in a public GitHub repository. People install it by pasting the repository's link into the hub, under Home, Community app, Add from GitHub.

Community apps work in Solutions Hub 0.2 and newer.

This guide covers everything you need: the files, what your app can and can't do, and how to publish and update it.

## Contents

- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [The app file: solutions-app.json](#the-app-file-solutions-appjson)
- [Talking to the hub: hub.js](#talking-to-the-hub-hubjs)
- [Looking like the hub: hub.css](#looking-like-the-hub-hubcss)
- [What the sandbox allows](#what-the-sandbox-allows)
- [Using other languages](#using-other-languages)
- [Publishing and updates](#publishing-and-updates)
- [Testing in a browser](#testing-in-a-browser)
- [Limits](#limits)
- [A complete example](#a-complete-example)
- [Good manners](#good-manners)

## How it works

- Your app runs inside the hub in a locked sandbox, the same way a web page runs in a browser tab.
- It can't see the hub, Snicker, the hub password or anyone's files. It can't call the hub's own commands.
- It can use the internet, like any website.
- For anything else, it asks the hub through a small library, `hub.js`. The hub decides: for example, it shows its own file picker so the person chooses which file your app gets.
- When someone installs your app, the hub downloads your newest GitHub release (or your newest code if you have no release), shows them what your app can do, and installs it only if they agree.

Apps are made of HTML, CSS, JavaScript and the files they load (pictures, fonts, sounds, WebAssembly). You can write them in many languages, as long as they end up as those; see [Using other languages](#using-other-languages). Programs such as .exe files can't be part of an app.

## Quick start

1. Create a public repository on GitHub, for example `my-timer`.
2. Add a file called `solutions-app.json` at the top of the repository:

   ```json
   {
     "name": "My Timer",
     "description": "A simple countdown timer.",
     "version": "1.0.0",
     "author": "Sam Rivers",
     "entry": "index.html",
     "icon": "icon.svg",
     "permissions": []
   }
   ```

3. Add `index.html`, and load the hub library in it:

   ```html
   <!doctype html>
   <html>
   <head>
     <meta charset="utf-8">
     <link rel="stylesheet" href="_hub/hub.css">
   </head>
   <body>
     <h1>My Timer</h1>
     <script src="_hub/hub.js"></script>
     <script src="app.js"></script>
   </body>
   </html>
   ```

4. Add an `icon.svg` (square, simple shapes work best at small sizes).
5. On GitHub, go to Releases, Draft a new release, give it a tag such as `v1.0.0`, and publish it.
6. In Solutions Hub, go to Home, Community app, Add from GitHub, and paste `https://github.com/your-name/my-timer`.

Your repository will look like this:

```
my-timer/
  solutions-app.json
  index.html
  app.js
  style.css      (optional)
  icon.svg       (optional)
```

You don't need to copy `hub.js` or `hub.css` into your repository. The hub provides them at `_hub/hub.js` and `_hub/hub.css` for every app.

## The app file: solutions-app.json

| Field | Required | What it is |
|---|---|---|
| `name` | Yes | The app's name, 1 to 40 characters. Shown on Home and in the sidebar |
| `description` | No | One or two sentences, up to 300 characters. Shown on the Home tile and before installing |
| `version` | No | Your version number, such as `1.2.0`. Shown next to the name |
| `author` | No | Your name, or your team's, up to 50 characters. Shown as "By ..." on the Home tile and as "Made by ..." before installing. Leave it out and your GitHub account name is used. Your GitHub link is always shown too, so people can see who really published it |
| `entry` | No | The page that opens first. Defaults to `index.html`. Must be an .html file |
| `icon` | No | An `.svg` or `.png` file in your repository, up to 512 KB. Square works best |
| `permissions` | No | A list of extra things your app needs: `"files"` and `"notifications"`. Leave it empty if you need neither |

Before installing, people see what your app can do. Every app can use the internet and keep its own saved data. The permissions add:

| Permission | What it allows |
|---|---|
| `files` | `hub.files.open()` and `hub.files.save()`. The person picks the file or the place to save every time |
| `notifications` | `hub.notify()`. Notifications show your app's name |

Anything else in `permissions` is ignored, and the person is told so.

## Talking to the hub: hub.js

Load it with `<script src="_hub/hub.js"></script>` before your own scripts. It creates `window.SolutionsHub`. Every function returns a Promise, so use `await` or `.then()`.

If your page is in a subfolder, adjust the path, for example `../_hub/hub.js`.

### Getting started

```js
const hub = window.SolutionsHub;

hub.ready.then((app) => {
  // app = { id, name, version, repo, permissions, theme }
  console.log("Running as", app.name, app.version);
});
```

Wait for `hub.ready` before calling anything else.

### Saving data: hub.storage

Each app has its own private storage, kept encrypted on the person's computer with the rest of the hub. No other app can read it. Values are text; use `getJSON` and `setJSON` for objects and lists.

```js
await hub.storage.set("name", "Sam");
const name = await hub.storage.get("name");        // "Sam", or null if not set
await hub.storage.setJSON("todos", [{ text: "Milk", done: false }]);
const todos = await hub.storage.getJSON("todos", []); // [] if not set
await hub.storage.remove("name");
const keys = await hub.storage.keys();             // ["todos"]
await hub.storage.clear();                         // deletes everything this app saved
```

Your app has up to 5 MB in total. Keys can be up to 200 characters.

Browser storage (`localStorage`, `sessionStorage`, IndexedDB and cookies) doesn't work in the sandbox. Use `hub.storage` instead.

### Files: hub.files (needs "files")

```js
// Ask the person to pick a file. Resolves null if they cancel.
const f = await hub.files.open({ extensions: ["txt", "md"], as: "text" });
if (f) console.log(f.name, f.size, f.text);

// as: "text" (default) gives f.text
// as: "bytes" gives f.bytes, a Uint8Array
// as: "dataUrl" gives f.dataUrl, handy for showing a picture in an <img>
const pic = await hub.files.open({ extensions: ["png", "jpg"], as: "dataUrl" });
if (pic) document.querySelector("img").src = pic.dataUrl;

// Ask the person where to save. Resolves true if saved, false if they cancel.
const saved = await hub.files.save({ name: "notes.txt", data: "Hello" });
// data can be text, a Uint8Array, an ArrayBuffer or a Blob
```

Files can be up to 50 MB. Your app only ever gets the file the person picked, never a path or anything else on their computer.

### Notifications: hub.notify (needs "notifications")

```js
await hub.notify("Timer finished", "Your 5 minutes are up.");
```

The hub puts your app's name in front of the title.

### Copying: hub.copy

```js
await hub.copy("Some text");
```

### Opening a website: hub.openLink

```js
const opened = await hub.openLink("https://example.com/help");
```

The hub asks the person first, showing the full address, then opens it in their browser. Links with `target="_blank"` and `window.open()` don't work in the sandbox, so use this instead.

### When something goes wrong

A refused request rejects its Promise with an `Error` whose message explains why, for example when your app uses `hub.notify` without the `notifications` permission:

```js
try {
  await hub.notify("Hello");
} catch (e) {
  console.log(e.message);
}
```

## Looking like the hub: hub.css

`_hub/hub.css` is optional. It gives your app the hub's dark colours, font and buttons:

```html
<link rel="stylesheet" href="_hub/hub.css">
```

It styles `body`, headings, links, `button`, `input`, `textarea` and `select`, and adds:

| Class | Use |
|---|---|
| `hub-card` | A panel with a border and rounded corners |
| `hub-muted` | Grey secondary text |
| `hub-primary` | On a `button`, the yellow main action |

And these colours, which you can use in your own CSS:

```css
var(--hub-bg)      /* page background */
var(--hub-panel)   /* cards */
var(--hub-panel2)  /* buttons */
var(--hub-line)    /* borders */
var(--hub-text)    /* text */
var(--hub-muted)   /* secondary text */
var(--hub-yellow)  /* highlight */
var(--hub-mint)    /* success */
var(--hub-red)     /* warnings */
```

## What the sandbox allows

| Works | Doesn't work, use this instead |
|---|---|
| HTML, CSS, JavaScript, WebAssembly | Programs, browser extensions |
| `fetch()` and WebSockets to any website | |
| Pictures, fonts, sounds and video from your repository or the web | |
| Canvas, WebGL, Web Audio | |
| Forms handled in JavaScript | Forms that post to a server: use `fetch()` |
| | `localStorage`, IndexedDB, cookies: use `hub.storage` |
| | `alert()`, `confirm()`, `prompt()`: show your own message in the page |
| | `window.open()`, `target="_blank"`: use `hub.openLink()` |
| | `<a download>`: use `hub.files.save()` |
| | Camera, microphone, location, USB, Bluetooth |
| | `<iframe>` inside your app |

Two more things to know:

- **Use `hub.files.open()` for files**, rather than `<input type="file">`, which doesn't work reliably inside the hub.
- **Use relative paths.** Write `style.css` or `img/logo.png`, not `/style.css`. The hub serves your app from its own folder.
- **Websites see your app's origin as `null`.** When you `fetch()` a website, it must allow requests from any origin (CORS `Access-Control-Allow-Origin: *`). Public APIs usually do. If one doesn't, your app can't use it directly.

## Using other languages

The hub runs what a web browser runs: HTML, CSS, JavaScript and WebAssembly. Many languages turn into one of those, so you aren't limited to plain JavaScript:

| Language | How it runs |
|---|---|
| JavaScript | Directly. The simplest choice |
| TypeScript, Dart, Kotlin, Elm, ReScript | Turned into JavaScript by their own tools |
| React, Vue, Svelte, Angular | JavaScript frameworks, built with their own tools |
| C, C++, Rust, Go, C#, Zig, AssemblyScript | Turned into WebAssembly |
| Python | Through Pyodide, which runs Python as WebAssembly |

The hub doesn't build or compile anything. It runs the finished files in your release exactly as they are. So with any language except plain JavaScript:

1. Build your app on your own computer. Most tools put the finished files in a folder such as `dist`.
2. Commit that folder to your repository, so it's in your release.
3. Point `entry` in `solutions-app.json` at the finished page, for example `"entry": "dist/index.html"`.
4. From a page inside a folder, load the hub library with `../_hub/hub.js` (one `../` for each folder deep).

Many projects leave `dist` out of git with a `.gitignore` line. Remove that line, or the hub won't find your app.

### TypeScript

Save this as `hub.d.ts` in your project so TypeScript knows the hub's commands:

```ts
// Types for the Solutions Hub library (window.SolutionsHub).
interface HubAppInfo { id: string; name: string; version: string; repo: string; permissions: string[]; theme: string; }
interface HubOpenedFile { name: string; size: number; text?: string; bytes?: Uint8Array; dataUrl?: string; }
interface SolutionsHubApi {
  ready: Promise<HubAppInfo>;
  readonly app: HubAppInfo | null;
  storage: {
    get(key: string): Promise<string | null>;
    set(key: string, value: string): Promise<void>;
    remove(key: string): Promise<void>;
    keys(): Promise<string[]>;
    clear(): Promise<void>;
    getJSON<T>(key: string, fallback?: T): Promise<T>;
    setJSON(key: string, value: unknown): Promise<void>;
  };
  files: {
    open(opts?: { extensions?: string[]; as?: "text" | "bytes" | "dataUrl"; title?: string }): Promise<HubOpenedFile | null>;
    save(opts: { name: string; data: string | Uint8Array | ArrayBuffer | Blob }): Promise<boolean>;
  };
  notify(title: string, body?: string): Promise<void>;
  copy(text: string): Promise<boolean>;
  openLink(url: string): Promise<boolean>;
}
interface Window { SolutionsHub: SolutionsHubApi; }
```

A `tsconfig.json` that builds `src` into `dist`:

```json
{
  "compilerOptions": { "target": "ES2020", "module": "ES2020", "strict": true, "outDir": "dist", "rootDir": "src" },
  "include": ["src", "hub.d.ts"]
}
```

`src/app.ts`:

```ts
const hub = window.SolutionsHub;

interface Counter { count: number; }

async function start(): Promise<void> {
  const app = await hub.ready;
  const state = await hub.storage.getJSON<Counter>("counter", { count: 0 });
  const label = document.getElementById("count") as HTMLElement;
  const show = () => (label.textContent = String(state.count));
  show();
  (document.getElementById("add") as HTMLButtonElement).onclick = async () => {
    state.count += 1;
    await hub.storage.setJSON("counter", state);
    show();
  };
  (document.getElementById("who") as HTMLElement).textContent = app.name + " " + app.version;
}

start();
```

`dist/index.html`, written by hand next to the built `app.js`:

```html
<!doctype html>
<html>
<head><meta charset="utf-8"><link rel="stylesheet" href="../_hub/hub.css"></head>
<body>
  <h1>Counter</h1>
  <p class="hub-muted" id="who"></p>
  <div class="hub-card"><p>Count: <strong id="count">0</strong></p><button class="hub-primary" id="add">Add one</button></div>
  <script src="../_hub/hub.js"></script>
  <script type="module" src="app.js"></script>
</body>
</html>
```

And in `solutions-app.json`, `"entry": "dist/index.html"`. Run `npx tsc`, commit, and publish a release.

### WebAssembly (C, C++, Rust and others)

Put the `.wasm` file in your repository and load it from your JavaScript. The hub serves `.wasm` files the way browsers expect, so `WebAssembly.instantiateStreaming` works.

In C, `src/maths.c`:

```c
int add(int a, int b) { return a + b; }
int fib(int n) { int a = 0, b = 1; for (int i = 0; i < n; i++) { int t = a + b; a = b; b = t; } return a; }
```

Build it with clang:

```
clang --target=wasm32 -nostdlib -O2 -Wl,--no-entry -Wl,--export-all -o maths.wasm src/maths.c
```

In Rust, make a library project with `cargo new --lib maths`, add this to `Cargo.toml`:

```toml
[lib]
crate-type = ["cdylib"]
```

put this in `src/lib.rs`:

```rust
#[no_mangle]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

and build it:

```
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
```

Then copy `target/wasm32-unknown-unknown/release/maths.wasm` next to your `index.html`.

Either way, use it from your page:

```html
<script src="_hub/hub.js"></script>
<script>
  WebAssembly.instantiateStreaming(fetch("maths.wasm")).then(({ instance }) => {
    const { add } = instance.exports;
    document.body.append("2 + 3 = " + add(2, 3));
  });
</script>
```

Bigger projects usually use a helper such as wasm-pack for Rust or Emscripten for C and C++. Both work the same way: build on your computer, commit the finished files, and load them from your page.

## Publishing and updates

The hub installs, in this order:

1. Your newest GitHub release (the one marked Latest). Recommended.
2. If you have no release, the newest code on your main branch. People are told this, because the code can change without a new version number.

To publish an update, bump `version` in `solutions-app.json`, then publish a new release with a new tag. People don't get it automatically: they press Check for update on your app's page or in Settings, see what's changing, and choose whether to update. Their saved data is kept.

The hub reads only the files in your release, so anything else in your repository (a README, screenshots, a licence) is fine to keep there. Write your README for the people installing your app: what it does, what it uses the internet for, and what it saves.

The repository has to be public. The hub can't install from private repositories.

## Testing in a browser

You can build most of your app in an ordinary browser before publishing. `hub.js` only exists inside the hub, so add this stand-in while you test. Put it in a file called `hub-test.js` and load it instead of `_hub/hub.js`:

```js
// A stand-in for the hub while testing in a browser. Don't publish this file.
window.SolutionsHub = {
  ready: Promise.resolve({ id: "test", name: "Test", version: "0", repo: "you/app", permissions: ["files", "notifications"], theme: "dark" }),
  storage: {
    get: async (k) => localStorage.getItem(k),
    set: async (k, v) => localStorage.setItem(k, String(v)),
    remove: async (k) => localStorage.removeItem(k),
    keys: async () => Object.keys(localStorage),
    clear: async () => localStorage.clear(),
    getJSON: async (k, d = null) => { try { return JSON.parse(localStorage.getItem(k)) ?? d; } catch { return d; } },
    setJSON: async (k, v) => localStorage.setItem(k, JSON.stringify(v)),
  },
  files: {
    open: async () => { console.log("files.open"); return null; },
    save: async (o) => { console.log("files.save", o.name); return true; },
  },
  notify: async (t, b) => console.log("notify:", t, b),
  copy: async (t) => navigator.clipboard.writeText(t),
  openLink: async (u) => { window.open(u); return true; },
};
```

Then open your folder with any local web server, for example `python -m http.server`, and visit `http://localhost:8000`. When it works, switch the script back to `_hub/hub.js`, publish a release, and install it in the hub to check it there.

## Limits

| What | Limit |
|---|---|
| Download size | 40 MB |
| Size once unpacked | 80 MB |
| Number of files | 4,000 |
| Saved data per app | 5 MB |
| Files opened or saved | 50 MB each |
| Name | 40 characters |
| Description | 300 characters |
| Author | 50 characters. Only apps from the Project Solutions account can use the name Project Solutions |

## A complete example

A to-do list that saves to the hub and can export to a file.

`solutions-app.json`:

```json
{
  "name": "Little List",
  "description": "A to-do list that stays on your computer.",
  "version": "1.0.0",
  "author": "Sam Rivers",
  "icon": "icon.svg",
  "permissions": ["files"]
}
```

`index.html`:

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <link rel="stylesheet" href="_hub/hub.css">
  <style>
    li { display: flex; gap: 10px; align-items: center; padding: 6px 0; }
    .done { text-decoration: line-through; color: var(--hub-muted); }
    form { display: flex; gap: 8px; margin-bottom: 16px; }
    form input { flex: 1; }
  </style>
</head>
<body>
  <h1>Little List</h1>
  <div class="hub-card">
    <form id="add">
      <input id="text" placeholder="Something to do" autocomplete="off">
      <button class="hub-primary">Add</button>
    </form>
    <ul id="list" style="list-style: none; padding: 0; margin: 0"></ul>
    <p><button id="export">Export as text</button></p>
  </div>
  <script src="_hub/hub.js"></script>
  <script src="app.js"></script>
</body>
</html>
```

`app.js`:

```js
const hub = window.SolutionsHub;
let items = [];

function draw() {
  const list = document.getElementById("list");
  list.textContent = "";
  items.forEach((item, i) => {
    const li = document.createElement("li");
    const box = document.createElement("input");
    box.type = "checkbox";
    box.checked = item.done;
    box.onchange = () => { item.done = box.checked; save(); };
    const label = document.createElement("span");
    label.textContent = item.text;
    if (item.done) label.className = "done";
    const del = document.createElement("button");
    del.textContent = "Remove";
    del.onclick = () => { items.splice(i, 1); save(); };
    li.append(box, label, del);
    list.append(li);
  });
}

async function save() {
  await hub.storage.setJSON("items", items);
  draw();
}

document.getElementById("add").onsubmit = (e) => {
  e.preventDefault();
  const input = document.getElementById("text");
  if (!input.value.trim()) return;
  items.push({ text: input.value.trim(), done: false });
  input.value = "";
  save();
};

document.getElementById("export").onclick = () => {
  const text = items.map((i) => (i.done ? "[x] " : "[ ] ") + i.text).join("\n");
  hub.files.save({ name: "list.txt", data: text });
};

hub.ready.then(async () => {
  items = await hub.storage.getJSON("items", []);
  draw();
});
```

Notice that the app uses textContent, not innerHTML, for anything typed in. Do the same in your own apps.

## Good manners

People are trusting you with their computer. Please:

- Say plainly in your description and README what your app does with the internet. If it sends anything anywhere, say what and where.
- Don't collect data you don't need, and don't add trackers or adverts.
- Use text (`textContent`), not `innerHTML`, for anything that came from the person or from the internet.
- Keep your releases small, and say what changed in each one.

Questions about making apps go in [Discussions](../../discussions). Never post join codes, keys, recovery phrases or anything personal there.
