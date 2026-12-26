<h1 align="center">Quick.Replit</h1>
<p align="center">
  <img src="assets/banner.svg" alt="Quick.Replit banner: a quick and easy wrapper for the Replit Database" width="100%">
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/quick.replit"><img alt="npm version" src="https://img.shields.io/npm/v/quick.replit.svg?style=for-the-badge"></a>
  <a href="https://www.npmjs.com/package/quick.replit"><img alt="npm downloads" src="https://img.shields.io/npm/dt/quick.replit?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/quick.replit/blob/master/LICENSE"><img alt="License: AGPL 3.0" src="https://img.shields.io/github/license/Lebyy/quick.replit?style=for-the-badge"></a>
  <a href="https://quickreplit.js.org"><img alt="Documentation" src="https://img.shields.io/badge/documentation-yes-brightgreen?style=for-the-badge"></a>
  <a href="https://discord.gg/pndumb6J3t"><img alt="Support Discord" src="https://img.shields.io/badge/Chat-Discord-7289d9?style=for-the-badge&logo=discord"></a>
</p>

A quick and easy wrapper for the Replit Database. It uses `REPLIT_DB_URL` and `node-fetch` to read and write JSON values by key.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Flow: your app calls the Database class, which sends HTTP requests through node-fetch to the Replit Database URL." width="100%">
</p>

## ✨ Features

- 🧑 Beginner friendly
- 🔑 Key-value based
- ⚙️ Asynchronous methods
- 📦 Similar API to `quick.db`
- 🚀 Import and export helpers
- 💥 Events: `ready`, `error`, `debug`
- 🔤 TypeScript typings in `typings/index.d.ts`

## 📦 Install

```sh
npm install quick.replit
```

## 🚀 Usage

```js
const { Database } = require("quick.replit");
const db = new Database(process.env.REPLIT_DB_URL);

await db.set("foo", "bar");
console.log(await db.get("foo")); // "bar"
await db.delete("foo");
```

More methods:

```js
await db.push("list", "item");
await db.pull("list", "item");
await db.math("coins", "+", 30);
await db.startsWith("money");
await db.ping();
```

## 🧰 Methods

`set`, `setMany`, `write`, `delete`, `fetch`, `get`, `exists`, `has`, `typeof`, `all`, `raw`, `listall`, `math`, `add`, `subtract`, `startsWith`, `push`, `pull`, `type`, `clear`, `deleteAll`, `ping`.

## 🔗 Links

- [Documentation](https://quickreplit.js.org)
- [npm package](https://www.npmjs.com/package/quick.replit)
- [Issues](https://github.com/Lebyy/quick.replit/issues)
- [Support Discord](https://discord.gg/pndumb6J3t)

## 👤 Author

Built by **Lebyy**.

## 📝 License

[AGPL 3.0](https://github.com/Lebyy/quick.replit/blob/master/LICENSE)
