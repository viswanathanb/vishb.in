---
title: Home Cluster
sidebar_position: 93
hide_title: true
categories: homelab, k3s, kubernetes, ansible, postgres, flux, gogs, zot, cloudflare, tailscale, netbird, agentgateway, azure, ollama, vllm, ai
---

# A Kubernetes Cluster at Home, for (Almost) Nothing

There is probably a computer in your home that nobody has switched on this year. An old office desktop, a laptop with a tired battery. Together they make a perfectly good Kubernetes cluster, one that can host a public website, a few private apps and a real database, with **no monthly bill and no open port on your router**.

This is a reference architecture based on the cluster I run at home: **Ubuntu**, **K3s**, **Postgres**, **Gogs**, **Zot**, **Flux** and a **Cloudflare Tunnel**, all set up by **Ansible**, with **Tailscale** or **NetBird** if you want to reach it when you are out, and **agentgateway** in front of **Azure AI Foundry** for apps that use AI models. There is no code here, just the pieces, how they fit, and why. It is the small cousin of [the private AKS cluster](/private_aks): the same ideas, without the invoice.

![A home cluster reached through a Cloudflare Tunnel and a private network](/home-k3s/overview.svg)

---

## The Pieces

| Piece | Its job | Why this one |
|---|---|---|
| **Ubuntu Server** | the operating system | boring, well documented, runs on almost any old machine |
| **Ansible** | sets up the machines | one playbook, run from your laptop, nothing to install on the machines |
| **K3s** | Kubernetes | one small program, with an ingress, storage and load balancer included |
| **Postgres** | the database | one is enough for everything at home |
| **Gogs** | your Git server | tiny, and your code stays at home |
| **Zot** | your image registry | one container that stores images and nothing else |
| **Flux** | deploys your apps | fetches changes by itself, so nothing has to reach in |
| **Cloudflare Tunnel** | public access | no port forwarding, free certificates, hides your home address |
| **Tailscale or NetBird** | private access from outside | optional, and free at this size |
| **agentgateway** | one door to the AI models | open source, one container, a key and a budget per app |
| **Azure AI Foundry** | the AI models | Claude, GPT and Mistral behind one account, paid per use |
| **Ollama or vLLM** | small models at home | optional, for private or simple jobs |

---

## 1. The Machines

K3s asks for very little: 2 CPU cores and 2 GB of memory for the server, half a gigabyte for each worker. What you run on top decides the rest. A used office desktop with 16 GB is a luxurious start.

- **Start with one machine.** One is a complete cluster. Add workers when you run out of memory, not before.
- **Use an SSD.** Databases and Kubernetes both write all the time, and an old spinning disk or an SD card is what makes a home cluster feel slow.
- **Use a cable.** Wi-Fi works until the evening somebody streams a film.
- **Give each machine a fixed address** in your router's settings. When the server's address changes, the workers can't find it.
- **Laptops need two settings:** don't sleep when the lid closes, and keep the battery from sitting at 100%. In return you get a built-in backup battery.

---

## 2. Ansible: Never Set Up a Machine Twice

You can install all of this by hand in an evening. The trouble starts a year later, when a disk dies and you try to remember what you typed.

Ansible turns that evening into a file. You keep a list of your machines and a playbook that says what each one should have. It runs on your laptop and talks to the machines over plain SSH, so there is nothing to install on them first.

![Ansible sets up the server and the workers over SSH, then Flux takes over inside the cluster](/home-k3s/ansible.svg)

**The server** gets everything: system settings, Docker, K3s, Gogs and Zot. **A worker** gets the settings and K3s, and joins. Adding a machine is one new line in the list and one more run.

What makes a playbook worth having:

- **It can be run again.** Each step checks first and changes only what differs. A second run that changes nothing is the proof that your notes match reality.
- **It checks its own work.** After each piece it waits until the thing answers: the registry responds, the node is ready. A playbook that ends without errors should mean a cluster that works.
- **Versions are pinned** in one place, so an upgrade is a changed number and a run, not a surprise.
- **Passwords are never in it.** They are generated on the first run and kept in a folder that Git ignores. A worker's join token is read from the server when it is needed, and written down nowhere else.
- **It hands you the keys at the end:** the cluster's access file and the addresses of everything, ready on your laptop.

Draw one clear line: **Ansible owns the machines, Flux owns what runs in the cluster.** If both manage the same thing, they will quietly undo each other's work.

A playbook is also the best place for the odd fixes you would otherwise forget. One of mine: on Ubuntu 26.04, a security default stops processes inside a container from signalling each other, and Postgres hangs forever while starting. It is one setting, it took an evening to find, and no new machine will ever have the problem again.

---

## 3. K3s: Kubernetes Without the Ceremony

K3s is real Kubernetes in a single program. What makes it right for a home is what comes in the box: **Traefik** to route web traffic, a **load balancer** that uses your machines' own addresses, **storage** on the local disk, and support for **network policies**.

One machine is the server, the others join as workers. If the server is off, running apps keep running, but nothing new is scheduled until it is back. Three servers would solve that. At home, one server and a good backup is the better deal.

The thing to understand early is **storage**. K3s puts an app's data on the disk of the machine it runs on, so that app is tied to that machine. A website with no data moves freely between machines. A database does not.

---

## 4. Gogs and Zot: Your Own Git and Registry

A cluster needs two things from outside: the description of what to run, and the images to run. Both can live at home.

**Gogs** is a Git server with a web page, in one small container with its own little database file. Turn off self-registration and require a sign-in to see anything, and it is ready.

**Zot** is a container registry and nothing more. Builds push to it over your home network, which is a lot faster than sending images to the internet and back. Let it clean up by itself: keep the last few versions of each image, or it will eat the disk.

**Run both next to the cluster, not inside it.** They are plain Docker containers on the server. If they ran in Kubernetes, the cluster would need them to start, and they would need the cluster to start.

Two honest warnings:

- **A simple Zot has no password and no encryption.** K3s has to be told to accept that. It also means anyone on your Wi-Fi can replace an image that your cluster will run. Let only your own machines reach it, or turn on sign-in and a certificate. Never put it on the tunnel.
- **Don't keep the only copy of the plans inside the house they describe.** If Gogs and the cluster share a disk, they die together. Mirror the repositories to a second machine or a free private repository elsewhere. The playbook itself belongs there too.

If that sounds like two things too many, a free hosted Git repository with its registry does the same job. Start there and move home later.

---

## 5. Public Access: Cloudflare Tunnel

The old way was to forward a port on the router and hope. The tunnel turns it around: a small program in the cluster, `cloudflared`, dials *out* to Cloudflare, and visitors' requests come back down the same line.

- **Your home address stays private.** Visitors only ever see Cloudflare.
- **It works behind any provider**, including those that share one public address among many homes, where port forwarding isn't possible at all.
- **Certificates are Cloudflare's job**, and so is absorbing most of the junk traffic.
- **Only the hostnames you list are published.** Everything else gets a plain "not found".

You need a domain managed at Cloudflare. That is the one thing on this page that costs money: usually 10 to 15 dollars a year.

**Cloudflare Access** can put a sign-in page in front of a hostname, free for up to 50 people. It is a good fit for something a few friends should see and nobody else.

The trade-off: Cloudflare ends the HTTPS connection, so it can read what passes through. For a blog that doesn't matter. For your family's documents, use the private route below.

---

## 6. Private Access: Tailscale or NetBird

At home you reach the cluster directly. Skip this part if you never need it from anywhere else.

![Public apps through Cloudflare, private ones through Tailscale or NetBird, and directly at home](/home-k3s/doors.svg)

Both build a private, encrypted network between *your* devices, on top of WireGuard. Both work without opening a port. Install one on the server and on your phone and laptop, and the cluster is there wherever you are.

| | Tailscale | NetBird |
|---|---|---|
| **Free plan** | up to 6 users, unlimited personal devices | up to 5 users, 100 machines |
| **Open source** | the apps mostly, not the control server | all of it, server included |
| **Run the server yourself** | with Headscale, a separate project | yes, supported |
| **In Kubernetes** | a mature operator that gives each app its own name | a routing peer or an operator |
| **Pick it when** | you want it working in five minutes | you want to own every part of it |

Start with either one's hosted free plan. Running NetBird's own server means running something with a public address, which is the very thing this setup avoids.

Whichever you choose, **don't give every device access to everything**. The TV doesn't need your database.

---

## 7. Flux: Deploying Without Reaching In

You could deploy by hand from your laptop. It works well until the day you can't remember what you changed.

![You push to Git, Flux fetches the change and applies it](/home-k3s/flux.svg)

With Flux, a Git repository describes what should run. Flux lives in the cluster, looks at the repository every few minutes, and makes the cluster match. Three things follow:

- **Nothing needs access to your home.** Flux asks, nobody pushes. That fits a network with no open ports perfectly.
- **Undo is a Git revert.**
- **A dead machine is an inconvenience.** Install Ubuntu, run the playbook, point Flux at the repository, restore the database, and it is back.

The repository is the one in Gogs. Flux can also read its instructions from Zot, packed up like an image. Then each release is one fixed bundle, and the cluster keeps working from it even when Gogs is off.

**Secrets don't belong in Git as they are.** Flux can decrypt them itself if you encrypt them first with SOPS. Keep the key somewhere other than the cluster.

---

## 8. Postgres: One Database, Well Looked After

Run one Postgres, and give each app its own database and its own login inside it. That is one thing to upgrade, one thing to back up, and no app can read another's data.

Three rules:

- **Pin the version.** A new major version of Postgres can't open the old one's files. Let that be a decision, not a surprise from a tag called `latest`.
- **Never publish it.** No tunnel, no port on the home network. Apps reach it inside the cluster, and you reach it through `kubectl`.
- **Back it up as if the disk will die**, because it is an old disk and it will.

![A nightly dump goes to another machine and, encrypted, outside the home](/home-k3s/backup.svg)

A nightly dump, copied to a second machine and to somewhere outside your home, is plenty. Cloudflare's R2 storage has 10 GB free, which holds a lot of compressed home database. Encrypt the copy before it leaves.

Then restore one. Once. An afternoon now is cheaper than finding out later that the files were empty.

---

## 9. AI Apps: agentgateway and Azure AI Foundry

Sooner or later something you run at home will want an AI model: a chat over your notes, an agent that sorts the photos, a script that summarises the news. An old desktop can't run a good model, so rent one, and put a gateway in between.

![Apps call agentgateway with their own key, and only the gateway calls Azure AI Foundry](/home-k3s/ai.svg)

**Azure AI Foundry** serves models from several makers behind one Azure account: Claude, GPT, Mistral and more. You deploy the ones you want and pay for the tokens you use, with no monthly fee. That is the line on this page that grows with use. An Azure budget only sends an email; it doesn't stop anything. The gateway is what stops it.

**agentgateway** is an open-source gateway built for AI traffic, a Linux Foundation project. Run it **standalone**: one container and one configuration file, next to Gogs and Zot on the server, the same way. It has a Kubernetes mode too, but at home that is more than you need.

What it gives you:

- **The real key lives in one place.** Only the gateway knows the Foundry key. Each app gets a key of its own, and a leaked one is revoked without touching the others.
- **A budget per app**, in dollars or tokens, over a day, a month or any window you pick. When an app has spent it, the gateway refuses its calls until the window turns over, or only records it, if you'd rather watch first. A runaway loop hits its budget instead of your card. The charge comes after each answer, so an app can go slightly over with its last call.
- **Rules per app.** Which models an app may use, and how many requests and tokens a minute.
- **A log of every request**, with its tokens and price, in SQLite or Postgres, and a built-in page to read it. Tell it to keep usage only, without the prompts, unless you need them: prompts are whatever people typed, and deserve the same care as the database.
- **The same door for tools.** It also sits in front of MCP servers, the tools agents call, and can allow each app only some of their tools.

Two rules make the gateway worth having:

- **Only the gateway may reach the models.** Your apps get the gateway's address, not the internet. If an app can call Foundry directly, someone will paste the real key into it.
- **Never put it on the tunnel.** It is for your apps, not for visitors. From outside, use the private route.

If you'd rather start with one provider's own API, the gateway still makes sense: changing the model or the provider later is a change in one file, not in every app.

### Models at Home: Ollama or vLLM

The architecture has room for a model of your own, behind the same gateway. **Ollama** runs open models (Llama, Qwen, Gemma, Mistral and many more) on an ordinary machine, on its processor or its graphics card if it has one. **vLLM** is built to serve a model quickly to many users at once, and wants a proper graphics card for it.

Be honest about what a small computer can do. An old desktop with 16 GB of memory holds a compressed model of a few billion parameters, and without a graphics card it answers at a few words a second. That is enough for:

- sorting, tagging and short summaries,
- turning documents into search indexes,
- anything that must not leave the house.

It is not enough for an agent that writes code or uses tools reliably, for long documents, or for anything you would compare with Claude or GPT. Those models need far more memory than a home has, which is why the hosted ones are where the real work goes.

For the gateway, a local model is just one more provider. The same key, the same budget (in tokens, since a local model has no price) and the same log. Send small and private jobs home and hard ones to Foundry, and move a job from one to the other by changing the gateway's file, not the app. If a graphics card comes later, that is where vLLM earns its place.

A graphics card working hard draws a few hundred watts, so it changes the electricity line below.

---

## 10. Keep It Away From the Rest of Your Home

This is the part most home cluster guides skip. A public app runs *inside your home network*, next to your laptop, your photos and the printer. If somebody breaks into it, that is where they are standing.

- **Fence in public apps.** A network policy that lets them reach their database and nothing on your home network is the most valuable thing on this page.
- **Include Gogs, Zot and agentgateway in that fence.** They sit on the server itself, so a policy that only protects the other apps forgets them.
- **Put the cluster on a network of its own** if your router can do it. Many have a guest network that does most of the job.
- **Don't run apps as root**, and don't give them Kubernetes permissions they didn't ask for.
- **Let Ubuntu install security updates by itself**, and update K3s every few months.
- **Turn on two-factor sign-in** for Cloudflare, Gogs, Azure and Tailscale or NetBird. Those accounts are the real keys to your house, and Azure's is also a credit card.

---

## What It Really Costs

| Item | Cost |
|---|---|
| Ubuntu, Ansible, K3s, Postgres, Gogs, Zot, Flux, agentgateway | 0 |
| Cloudflare Tunnel, certificates, Access up to 50 people | 0 |
| Tailscale or NetBird, free plan | 0 |
| A private repository elsewhere, as the second copy | 0 |
| 10 GB of backup storage | 0 |
| The machines | 0, if they were in a cupboard |
| A domain | about 10 to 15 dollars a year |
| Electricity | about 11 kWh a month for each 15 watts |
| AI models on Azure AI Foundry | per token, only if you use them, up to the budgets you set |
| Ollama or vLLM, small models at home | 0, plus electricity |

So: no *monthly bill*, but not quite nothing. Electricity is the honest line. A small desktop that idles at 15 watts costs a couple of coffees a month at most. An old gaming PC that idles at 80 costs five times as much, and is the wrong machine for this. Measure with a plug-in meter before you decide.

The AI models are the other line. They cost nothing until an app uses them, and then what it uses, which is why each app gets its budget in the gateway before its first call.

Free plans also change. Nothing here locks you in: the cluster doesn't care whether its visitors come through Cloudflare or something else.

---

## When Not to Do This

- **Somebody else depends on it.** One power cut, one provider outage, and it is gone until you are home.
- **You store other people's personal data.** Then you are an operator with legal duties, and a cupboard is a hard place to explain.
- **You just want a blog.** A static host is free, faster, and never needs an update. This one runs on one.
- **You send a lot of data.** Your home's upload speed is the limit, and Cloudflare's free plan isn't meant for streaming video.

For learning Kubernetes, trying out ideas and running your own small things, I don't know of a better deal.

---

## Summary: The Shape of It

1. One old machine with Ubuntu, an SSD, a cable and a fixed address
2. An Ansible playbook that sets it up, and the next one too
3. K3s on it, and more machines later, only if you need them
4. Gogs for the plans and Zot for the images, beside the cluster, with a copy elsewhere
5. A Cloudflare Tunnel for the few things the world may see
6. Tailscale or NetBird for the things only you may see, if you need them from outside
7. Flux pulling everything, so the cluster can be rebuilt
8. One Postgres, a login per app, a backup outside the house
9. agentgateway as the only way to the models, with a key and a budget per app: Azure AI Foundry for real work, Ollama at home for small private jobs
10. A network policy between your public apps and your home

No open ports, no monthly bill, and a use for that laptop.
