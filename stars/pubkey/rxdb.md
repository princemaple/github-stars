---
project: rxdb
stars: 23468
description: The local-first database that runs on every JS runtime and replicates with your existing backend - no vendor, no lock-in - https://rxdb.info/
url: https://github.com/pubkey/rxdb
---

### The local-first database that runs on every JavaScript runtime and replicates with your existing backend

**Quickstart**  ·  **Documentation**  ·  **Examples**  ·  **Discord**  ·  **Premium**

  

What is RxDB?
-------------

RxDB (short for **R**eactive **D**ata**b**ase) is a local-first, NoSQL database for JavaScript applications. It runs in the browser, Node.js, Electron, React Native, Capacitor, Deno, and Bun.

Your app reads and writes to a database on the device, so it keeps working offline and queries do not wait for a server. Reactive means that you can not only query the current state, but **subscribe** to all state changes, like the result of a query or even a single field of a document. The Sync Engine replicates the data with your own backend in realtime.

import { createRxDatabase } from 'rxdb/plugins/core';
import { getRxStorageLocalstorage } from 'rxdb/plugins/storage-localstorage';

const myDatabase \= await createRxDatabase({
    name: 'mydatabase',
    storage: getRxStorageLocalstorage()
});

await myDatabase.addCollections({
    todos: {
        schema: {
            version: 0,
            primaryKey: 'id',
            type: 'object',
            properties: {
                id: { type: 'string', maxLength: 100 },
                name: { type: 'string' },
                done: { type: 'boolean', default: false }
            },
            required: \['id', 'name', 'done'\]
        }
    }
});

// Reactive query: emits a new result whenever a matching document changes.
myDatabase.todos
    .find({ selector: { done: false } })
    .$.subscribe(todos \=> console.log(todos.length + ' open todos'));

await myDatabase.todos.insert({ id: 'todo1', name: 'Learn RxDB' });
// > 1 open todos

  
▶ Watch "RxDB in 100 Seconds"

  Realtime Multiplayer Applications
-----------------------------------

A write on one device shows up in the UI of all other devices, browser tabs, and users. You do not have to write code for that. The query subscribes to the local database and the replication keeps the local databases in sync.

  Replicate with Your Existing Infrastructure
---------------------------------------------

RxDB provides a **battle-tested** Sync Engine for realtime replication with your existing infrastructure. You do not have to use a specific cloud or backend database. The protocol works by implementing two HTTP endpoints on your server, one to pull and one to push changes. A third endpoint that streams changes is optional and adds realtime updates.

There are also plugins that replicate with these backends out of the box:

GraphQL · CouchDB · WebSocket · WebRTC (P2P) · Supabase · Firestore · MongoDB · Appwrite · NATS · Google Drive · Microsoft OneDrive · RxServer

  Flexible Storage Layer
------------------------

RxDB is based on a storage interface that enables you to swap out the underlying storage engine. This increases **code reuse** because the same database code runs in different JavaScript environments. Switching storages is a configuration change, not a rewrite.

Environment

Storages

Browser

localStorage, IndexedDB, OPFS, Dexie.js, WebWorker, SharedWorker

Mobile and desktop

SQLite, Expo Filesystem, Node.js Filesystem

Server

MongoDB, FoundationDB

Everywhere

Memory, Memory Mapped, Remote

Some of these storages are part of RxDB Premium. The page Storage per Runtime lists for each runtime which storage is free and which is paid. The premium storages are faster than the free SQLite storage of the core.

No matter what kind of runtime you have, as long as it runs JavaScript, it can run RxDB:

  
Browsers

  
Node.js

  
Electron

  
React Native

  
Capacitor

  
Flutter

  
NativeScript

  All the Features That You Need
--------------------------------

RxDB has been developed since 2016. Over that time it has gained a set of features and plugins that covers what a local-first app needs, so you do not have to build these parts on your own.

Feature

What it does

Replication

Syncs the local database with any backend in realtime

Conflict Handling

Resolves conflicting writes of multiple clients with a custom handler

CRDT

Merges concurrent changes without a conflict handler

Storages

Stores the data in the storage engine that fits your runtime

Schema Validation

Validates each document against its JSON schema

Migration

Migrates the stored documents when the schema changes

Encryption

Encrypts document fields before they are written to disk

Compression

Reduces the size of the stored and replicated documents

Attachments

Stores binary data like images together with a document

Population

Loads the documents that a document references

Signals

Exposes query results as signals, refs, or other reactive primitives of your framework

State

Keeps reactive, persistent app state without a schema

Local Documents

Stores settings and metadata next to a collection

ORM

Adds your own methods to documents and collections

Middleware

Runs hooks before and after inserts, saves, and removes

Backup

Writes the database state to the filesystem

Logging

Logs the operations of the storage layer

Server

Serves collections to clients over REST and replication endpoints

TanStack DB

Uses RxDB as a persistent, synced collection in TanStack DB

  Used in Production
--------------------

RxDB has more than 23,000 GitHub stars and more than 500,000 npm downloads per month (December 2026). It is used in thousands of projects, from inspection apps that have to work without a connection to AI chat apps.

> We use RxDB as one shared data layer for our web and mobile apps. There is one schema, the same logic and the same database on both platforms. We even stream AI responses straight into RxDB and render them with live queries, and it is fast enough.
> 
> Venice.ai, USA (case study)

> We use RxDB because it works across multiple platforms and we need to store of a great deal of data, some users have tens of thousands of documents! RxDB was the only cross-platform, offline-first solution with good enough performance to meet our needs.
> 
> Readwise, USA

> We rely on RxDB to manage all our data in one place. Our custom store became unwieldy, so we switched to RxDB for schema migrations, real-time replication, conflict resolution, and reactive programming. Its push and pull handlers also integrate smoothly with our existing APIs.
> 
> myAgro, Africa

Read more reviews or add yours.

  Get Started
-------------

Install RxDB and RxJS:

npm install rxdb rxjs

Or copy this prompt into your coding agent (Claude Code, Cursor, Copilot, Codex) and let it do the setup:

```
Set up RxDB in this project: install rxdb and rxjs, create a database
with a todos collection, and show a reactive query that updates when
a todo changes. Use the RxDB docs at https://rxdb.info/llms.txt
```

Then follow the quickstart, read the documentation, or start from one of the example projects for Angular, React, Vue, Svelte, React Native, Electron, Ionic, Tauri, Flutter, Node.js, GraphQL, and Supabase.

  Support and Contribute
------------------------

-   Leave a star ⭐ on this repository.
-   Join the Discord to get help and to talk with other RxDB users.
-   Read this when you have found a bug.
-   Check out how you can contribute to this project.
-   Get RxDB Premium for faster storages on all runtimes and more plugins. The premium plugins fund the work on the open-source core.
-   Follow RxDB on LinkedIn and Twitter, or subscribe to the newsletter.

License
-------

The RxDB core is licensed under Apache-2.0.

More articles about RxDB

Angular Database, Frontend Database, localStorage, React Database, Browser Database, React Native Database, PWA Database, In-memory NoSQL database, JSON database, Angular IndexedDB, React IndexedDB, Optimistic UI, local database, React Native Encryption, Vue Database, jQuery Database, Vue IndexedDB, Firestore Alternative, Firebase Realtime Database Alternative, Ionic Storage, Electron SQLite, SQLite Sync, TanStack DB Offline, DDIL Database, Local-First Database Alternatives, JavaScript Vector Database, Browser Storage, JSON-Based Database, Mobile Database, React Storage, llms.txt
