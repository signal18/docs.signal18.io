---
title: Vigie, the assistant
taxonomy:
    category: docs
---

## 11.15.1 Vigie, the assistant

> **Available since:** replication-manager **v4.0.6** (the first release with the assistant plugin family, wire 1)

**Vigie** answers your questions about a cluster in the replication-manager GUI: *"What does WARN0084 mean on my cluster?"*, *"Why is my replica in error 1236?"*, *"How do I configure the number of backups kept?"*. It answers from two things only:

- the **documentation of the release you run**: the states of replication-manager and what raises them, the docs.signal18.io pages, the implementation notes, the API, every setting and the MCP tools;
- the **state of the cluster you ask about**: its open errors and warnings, its servers and their replication, and the settings your question names when you may read the cluster's settings.

Vigie is an enterprise plugin. It is on as soon as it is delivered with your plan: nothing to configure.

### How it answers

The **program** chooses what Vigie reads, never the model:

1. the state you name (`WARN0084`), then the setting, MCP tool or API path you name (`failover-limit`), then the open states of your cluster, then the documentation pages that match your words best;
2. if a word of your question appears nowhere in the documentation and you named no state, the program answers **"I don't know: the documentation does not cover …"** and no model runs;
3. the **model** writes the answer from that context only;
4. the program adds the states **quoted verbatim** (their message and what raises them: the model never rewrites a state) and the **Sources** line: the states and the pages the answer was written from. Check them: Vigie can be wrong.

Questions in French are understood: the usual French words of databases and operations are read as their English counterparts. The local model answers best in English.

### Asking

Click the **Vigie** button at the bottom right of any page: a chat window opens. It stays open while you move around the GUI, you can minimise it, and it keeps your conversation for the session. Drag it by its header to move it, and resize it by its corner: your browser remembers where it is and its size. Double-click its header to dock it back at the bottom right.

With a cluster open, Vigie answers about that cluster, whose name is in its header. With no cluster open, the header reads **your clusters** and Vigie answers from what you see:

- the clusters you can see, each with its topology, its servers, its open states and errors, and what your rights let you do there;
- your Cloud18 plan, your credit (in credits, 1 credit = 1 EUR, with the date of the balance) and whether your contract allows going into debit, when your Cloud18 sign-in carries them. A new balance is read when your Cloud18 sign-in renews, or when you sign in again.

**"Which of my clusters has errors?"** (or *"Lesquels de mes clusters sont en erreur ?"*, *"What's wrong?"* with no cluster open) is answered at once from the state of your clusters, without the model: each cluster you can see that has open errors, with each error's code and message as the GUI shows them and its number of warnings, then the clusters with warnings only and those with nothing open.

Questions about the documentation need no cluster at all. A question that names one of your clusters ("why is dev3 red?") is answered about that cluster. If your question is about one cluster and several of yours match, Vigie asks which one.

**"What can you do?"** (or *"que peux-tu faire ?"*, *"tu sers à quoi"*, *"comment tu peux m'aider"*, *"help"*, *"aide"*) is answered at once with what Vigie can do **for you on this instance**, read from your own rights: answer your questions about replication-manager; show the state of your clusters and say why one is in error; change a setting through a card you confirm; launch the actions you may run; create a cluster (when you may, or why not); list the catalogue. Each line appears only when your rights allow it, and three example questions follow as buttons. If you see no cluster and hold no grant here, Vigie says so plainly and tells you to ask the administrator of this replication-manager for access.

**"What next?"** (or *"comment j'avance"*, *"je fais quoi maintenant"*, *"par où commencer"*, *"where do I start?"*) is answered from your own state: with no cluster, the creation of one (or why you may not and whom to ask); with clusters in error, each one named with its first error and a **What is wrong with &lt;cluster&gt;?** button for its diagnosis; otherwise two or three useful next steps. The list of what Vigie can do follows.

A question in everyday words that the documentation does not cover (*"je suis bloqué"*, *"tu es là ?"*) gets that list too, after a one-line "I don't know". A precise question the documentation does not cover (a product, a code, a setting it does not know) keeps the plain "I don't know", which names what is not covered.

**"What apps are in the catalogue?"** (or *"tu as quoi comme applications au catalogue"*, *"which templates can I deploy?"*, *"quels produits peux-tu déployer ?"*) is answered at once from the app catalogue your cluster offers, the same templates as the New server window lists them: grouped into applications that run on the cluster's database, data services, and web servers, runtimes and tools, each with its image and port. The answer also lists what a new cluster runs: the database engines (MariaDB, MySQL, Percona, PostgreSQL) and the proxies (HAProxy by default, ProxySQL). If you read no cluster's catalogue, you get the instance's template names, the engines and the proxies, and how to get a cluster to deploy them in.

**Requests to do something** are answered with the GUI's own window for it, opened after a confirmation and with your rights, as if you opened it yourself:

- *"Create an app"*, *"tu peux m'aider à créer une nouvelle application ?"*: **Create an app in &lt;cluster&gt;** opens that cluster's New server window with the type set to app, where you pick a template; the answer lists the catalogue. Adding an app needs the **cluster-create-monitor** or **app-deployment** grant on the cluster.
- *"Add a server"*, *"ajoute un serveur"*: **Add a server to &lt;cluster&gt;** opens that cluster's New server window.
- *"Create a cluster"*, *"peux-tu me proposer un cluster de base de données ?"*, *"je veux un cluster"*, *"il me faut un cluster"*, *"I need a new cluster"*, *"set up a cluster for me"*: Vigie asks the New cluster window's questions, then opens it prefilled (below), under the rules above. When you may not create a cluster here, it says why.
- *"Run a backup"*, *"do a switchover"*: Vigie answers from the documentation and offers **Open &lt;cluster&gt;**, the cluster's page where you do it. Vigie never runs such an action from the chat.

French questions and small typos are understood: Vigie reads a word one or two letters away from a word it knows as that word, and the words it routes requests by (catalogue, template, application, product, help...) one letter away (*"Quel calalogue produit tu peux déployer"* is a catalogue question).

### Creating something: the window's questions in the chat

A request to create a cluster, an app or a server is answered with the questions of the window that creates it, one at a time: the name, the orchestrator and the plan of a new cluster; the template from the catalogue, the name and the port of a new app; the kind, the host and the port of a new server. A list is offered as buttons, and a choice can be typed by the start of its name or with a small typo ("word" or "wordpess" for wordpress). An answer the window would refuse is asked again with the window's own message and the choices, and **Cancel** stops at any step. Asking something else instead ("enter dev4", a question, a setting to change) abandons the questions, which Vigie says in one line ("Create app abandoned."), and answers it. After the last answer, Vigie opens the real window **prefilled with your answers**: you review them and confirm there, as usual. Nothing is created from the chat.

### The state of a cluster, and opening one

*"Quel est le status de dev4 ?"*, *"how is dev4?"*, *"pourquoi dev4 est en échec ?"*, *"what's wrong with my cluster?"*: Vigie answers at once. It first says why, when it can tell: for instance that every database service is stopped on the orchestrator (not a database crash), that the databases do not answer while their services run (a network or credential problem, with the last connection error), or that the master failed while replicas run (and what the failover settings do). Then it gives what the cluster's page shows: its topology, its servers with their role and state, each replication and its delay (CDC feeds and child clusters included), its proxies and apps, its open errors and warnings with their messages, and its last failover or switchover. With a cluster selected, there is no need to name it. A button under the answer opens the cluster.

*"Enter dev4"*, *"open dev4"*, *"va sur dev4"*: Vigie opens the cluster's page at once. A cluster name with a small typo is understood when only one of your clusters is that close.

### Launching an action

An answer can end with a card to launch an action: for instance **Start the services of dev4** when Vigie finds the cluster's services stopped. A card can also come from a request ("stop db2 on dev4"). The card says what the action does and with which arguments. Nothing runs before you click **Run**.

- **Destructive actions** (a stop, a switchover, a failover, a restore, a removal): type the name of the target (the server, the proxy, the app or the cluster) before Run is possible, as the dashboard's dangerous dialogs ask.
- **Missing arguments:** a card that still needs one (which server?) has **Fill in**. Vigie then asks for it in the chat, with your cluster's servers, proxies or apps as buttons.
- **The result** is shown on the card. A start of the cluster's services shows each service's outcome as it comes.

Every action is one of the instance's MCP tools, run with your own rights, and written to the cluster's log like any action. An action you may not run is not offered. Vigie runs it with your login, as the dashboard does. `mcp-server-auth` restricts which logins the MCP server accepts from its own clients, such as an AI assistant connected to it; it does not restrict Vigie.

*"Stop the services of dev4"*, *"démarre les services de dev4"*: Vigie offers the stop or the start of every service of the cluster as a card. The stop is destructive: type the cluster's name, and its failover is held until the services are started again (see [Starting and stopping a cluster's services](/provisioning/overview)). While the hold lasts, Vigie's state answer says so first and offers the start. The same start and stop are in the cluster menu: **Provision → Start Cluster Services**, **Stop Cluster Services**.

*"How do I create a child cluster?"*, *"un sous-cluster"*, *"a staging cluster"*: a child or a staging cluster is created from its parent's page, so Vigie answers with the button that opens that window, for the cluster you named or the one you are on.

### Changing a setting from the chat

*"Set failover-limit to 3"*, *"active le backup restic"*, *"passe la rétention à 7 jours"*: Vigie shows a card with the setting, where it applies (the cluster or the instance), its current value, the new one and its help line. Nothing changes until you click **Apply**, which makes the same change as the settings page, under your rights; after it, **Undo** sets the previous value back. When several settings match, or the value is unclear, Vigie asks with buttons. A secret is never changed from the chat, and a setting fixed in the configuration file is refused with the usual message. Actions on databases (a switchover, a backup) are not run from the chat: Vigie opens their page.

### Actions an answer proposes

An answer about a cluster can end with an **Action**: one of the actions your rights allow on that cluster, such as creating a child cluster. Its button opens the window or the page where you do it; Vigie never runs it.

### A new conversation

The pencil button in the window's header starts a new conversation: the history, a form in progress and a running question are dropped. The window keeps its place and its cluster. Vigie asks for a confirmation only when a form is half filled.

If you see no cluster and may create one, the answer offers **Create a cluster**. After a confirmation, it opens the New cluster window, and the creation is checked as usual. A cluster is free for the instance's administrator and for the person who registered the instance with Cloud18. For other users it is paid: it is offered only when the instance takes self-service clusters and your Cloud18 credit is positive, or your contract allows going into debit. With no credit left and no debit allowed, Vigie tells you so, with the date of your balance, and where to add credit. Vigie does not read the debit limit: when your contract allows going into debit, it offers Create a cluster whatever your balance, and the limit applies to your account as your contract says. On an instance that takes no self-service clusters, Vigie offers no paid cluster and says nothing about credit.

Type your question and click **Ask** (or Ctrl+Enter). One question is answered at a time for the whole instance; yours waits for its turn and the window shows its position, then what Vigie does: choosing the context, reading it, writing. You can cancel it.

Asking needs the **cluster-analyze** grant on the cluster. Only you see your answers; they stay 15 minutes.

An answer can end with an **Action** section:

- **Open**, next to each setting the answer's documentation cites (for example `failover-limit`, or the backup retention settings): it opens the page where the GUI shows that setting (the cluster's Setup, Maintenance or Configs tab, or the global settings), selects its tabs and section, then scrolls to the setting and highlights it. The chat window stays open. Where a setting is shown is read from the GUI's own source when Vigie's data is built, never guessed by the model. If you may not change the setting, the page opens read-only as usual; a setting you may not read is not offered.
- A button for an action (for example starting the replication of a replica): nothing runs until you click and confirm, the action goes through the usual API call with your own rights, and its result is shown under the button.

### Where the model runs

By default the model runs **on the replication-manager host**, in its own process: nothing leaves the host. It is a small model fine-tuned on replication-manager's documentation (Qwen2.5-0.5B, quantized Q4_K_M), run by llama.cpp inside the plugin. It needs about **0.6 GB** of memory, and replication-manager starts it only when that much is free, always keeping 512 MB for monitoring. An answer takes about 5 s on a recent CPU and 14 s on a 2012 Xeon with AVX only (4 threads, about 1,000 tokens of context).

The memory counted is what replication-manager may still use: the memory limit of its container or service (cgroup) less what it uses, never more than what the host has available. The processor needs AVX (x86) or the dot product instructions (ARM).

The assistant process is kept away from monitoring: it runs at the lowest CPU priority with at most half the CPUs, it is the first process the kernel stops when memory runs short, replication-manager stops it above its memory cap, when an answer takes too long, and after 10 minutes without a question.

### Using an external AI provider instead

An administrator can have the answers written by an external provider, for better answers on hard questions:

| Writer (`assistant-llm-provider`) | Endpoint (`assistant-llm-endpoint`) |
|---|---|
| `local` (default) | none: the model of the plugin |
| `anthropic` | Anthropic's API unless set |
| `mistral` | Mistral's API unless set |
| `openai-compatible` | required: any endpoint speaking the chat completions API |

Set the provider's model (`assistant-llm-model`, no default) and its key (`assistant-llm-api-key`).

**What leaves the instance then:** your question and the context the program chose: the documentation excerpts and the state of the cluster, **without any password or key** (secrets are removed, not masked). The panel says so above the question box. If the provider fails, the local model writes the answer and the panel says so.

The key is encrypted in the configuration, never shown again, never written in a log, and handed to the plugin on its standard input only.

### Settings

In **Settings > AI Assistant > Vigie** (administrators):

| Setting | Default | |
|---|---|---|
| `assistant-enabled` | `true` | Vigie on or off. Off, nothing starts and the cluster pages do not show it. |
| `assistant-llm-provider` | `local` | `local`, `anthropic`, `mistral` or `openai-compatible` |
| `assistant-llm-endpoint` | empty | the external provider's endpoint |
| `assistant-llm-model` | empty | the external provider's model |
| `assistant-llm-api-key` | empty | the external provider's key (a secret) |

The card also shows what the instance found: the plugin, the variant chosen and its memory, or why Vigie cannot answer.

### When Vigie cannot answer

The panel and the state **GWARN034** say why, for example:

- the plugin's build for this processor is not delivered;
- its data (the model and its index) is not delivered yet, or cannot be loaded;
- not enough memory: the state gives the memory the smallest variant needs and the memory available;
- no licence of this instance (then **GWARN031** says it for every commercial plugin).

Other states: **GWARN035** when questions were refused for a while because the queue was full; **GINF008** while the external provider fails and the local model answers in its place; **WARN0206** when the plugin's signature is refused.

### Delivery

The plugin is delivered with your plan, like the other enterprise plugins. Its data, the model (about 0.4 GB) and its index, is a public git repository that your instance's delivery repository links: replication-manager downloads it apart from the other deliveries, at the lowest priority, into `<datadir>/.pull-data/assistant`, and keeps one copy. On an instance without internet access, copy that repository's files into the same directory.
