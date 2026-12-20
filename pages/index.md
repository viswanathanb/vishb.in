---
title: Private AKS
sidebar_position: 94
hide_title: true
categories: azure, aks, kubernetes, postgres, keyvault, tailscale, cloudflare
---

# A Private AKS Cluster: A Reference Architecture

Create an AKS cluster with the defaults and its API server gets a public address. So does the container registry, and so does the key vault. Each of them asks for a login, but each is also one leaked credential or one careless firewall rule away from the whole internet.

This is the other version. The API server, the registry, the secrets and the database have **no public access**. The people who run it come in through a small Tailscale router. The apps you choose to publish go out through a Cloudflare Tunnel. Both dial *out*, so there is no VPN gateway, no bastion and no inbound port anywhere.

There is no code in this post. It is the shape of the thing and the reasons behind it, so you can build it with whatever tool you like.

![The VNet with the API server, nodes, registry, Key Vault and Postgres, reached through a Tailscale router](/private-aks/overview.svg)

---

## The Pieces

| Piece | How it is private | How people reach it |
|---|---|---|
| **API server** | an address in your own subnet | directly, through Tailscale |
| **Nodes** | no public IPs, out through a NAT gateway | they don't |
| **Registry (ACR)** | public access off, a private endpoint | directly, through Tailscale |
| **Key Vault** | public access off, a private endpoint | through the cluster only |
| **Postgres** | lives in a subnet of its own | through the cluster only |
| **Router VM** | no public IP, no open port | they don't, it only forwards |
| **Public apps** | no public IP, published by name | any browser, through Cloudflare |

One idea runs through all of it: **the network decides what you can reach, Entra ID decides what you can do.** Neither is trusted alone, and there are no shared passwords in either.

---

## 1. The Setup

Everything fits in a /24, because with Azure CNI *overlay* the pods don't take addresses from your VNet. Only the nodes do.

![A /24 divided into five subnets](/private-aks/addresses.svg)

The decisions that matter:

- **The API server lives in your subnet.** AKS calls this API Server VNet Integration. Nodes talk to it directly, and there is one small range to route and to write rules about.
- **No local admin.** The cluster's built-in admin certificate is switched off. Everyone signs in as themselves, and Azure role assignments say what they may do.
- **One way out.** Nodes and the router leave through a NAT gateway. Every subnet has Azure's default outbound access turned off, so whatever isn't attached to the gateway has no internet at all.
- **Postgres gets its own subnet**, delegated to it. This is chosen when the server is created, so decide early.
- **Ranges you won't need elsewhere.** The VNet must not overlap networks you may connect later, nor `100.64.0.0/10`, which Tailscale uses itself.

The order matters too: network and NAT gateway first, then the cluster, then the rest. AKS checks its way out when it is created, and fails without one.

---

## 2. Access for People

The router is a small Linux VM that joins your tailnet and announces a few addresses on the far side. It dials out, so nothing has to be opened. Your laptop runs the Tailscale app, and `kubectl` works as if you were sitting in the VNet.

What the router announces is deliberately short:

| Announced | Port | For |
|---|---|---|
| The API server's subnet | 443 | `kubectl` |
| The registry's two private addresses | 443 | pushing and pulling images |
| Azure's DNS server | 53 | finding the registry's private addresses |

The nodes, the database, Key Vault and everything else in the VNet are **not** on the list.

On the Tailscale side, the policy names one group of people and allows that group those addresses and ports. Two things to get right: remove the rule a new tailnet starts with, which lets everyone reach everything, and save the policy *before* the router joins, so its routes are approved automatically.

The router itself is a machine with a tag, not somebody's device. It doesn't disappear when a colleague leaves, and its key doesn't expire on a Sunday.

---

## 3. Access to the Registry

Images go in from people and build servers, and out to the nodes. Both use the same private endpoint, with different identities.

![People push through the router, nodes pull with their own identity](/private-aks/registry.svg)

- **Nodes pull with a managed identity** that may pull and nothing else. There are no image pull secrets to create, copy or rotate.
- **People push as themselves**, with a role that allows it. The registry's admin account stays off.
- **Public images can be imported** on Azure's side, without passing through your laptop. Copying what you depend on into your own registry also means a deleted tag somewhere else doesn't break your cluster.
- **It needs the Premium tier.** Private endpoints aren't available below it, and that is most of what the registry costs.

---

## 4. Access to Secrets

Key Vault has two kinds of visitors, and they should never share a door.

![An app reads secrets with a workload identity, a person changes them through the cluster](/private-aks/secrets.svg)

**Apps read.** Each app has its own identity in Entra ID, tied to its Kubernetes service account through *workload identity*. No key is stored anywhere: the cluster vouches for the service account, and Entra ID hands back a short-lived token. External Secrets uses it to copy what the app needs into the cluster.

**People write.** There is no route to Key Vault from your laptop. You go through the API server to a small relay pod that exists for one command and forwards the connection. The pod has no rights of its own. Key Vault sees *you*, checks *your* role, and logs *your* name.

Give each app **its own vault** rather than a folder in a shared one. Permissions stay simple, and a mistake in one app stays there. A vault costs next to nothing; its private endpoint is about seven dollars a month.

One honest caveat: once External Secrets has copied a secret, it is also a Kubernetes Secret. Whoever may read Secrets in that namespace can read it, so keep that role small.

---

## 5. Access to Postgres

The database works the same way. People use a relay pod and sign in with an Entra ID token instead of a password. Apps use their workload identity. With password logins switched off, there is no database password to leak.

It would take only one more route to put Postgres and Key Vault on the tailnet. The detour buys something:

![Tailscale, Kubernetes and Entra ID each check before anyone reaches the data](/private-aks/doors.svg)

Each check is run by a different system, with its own rules and its own log. A mistake in the tailnet policy doesn't open the database, and neither does an old role assignment in Azure.

Inside the cluster it is the other way round. By default **every pod** can open a connection to Postgres and Key Vault, so add a network policy that allows it only from the namespaces that need it.

---

## 6. Public Access for Your Apps

Some apps are meant for the world. The usual answer is a public load balancer, and with it a public address that gets scanned from its first hour. A **Cloudflare Tunnel** publishes the app without one.

![Visitors reach Cloudflare, and the cluster dials out to Cloudflare to fetch their requests](/private-aks/public.svg)

A small program called `cloudflared` runs in the cluster and opens a connection *out* to Cloudflare. Visitors connect to Cloudflare under your domain, and their requests come back down that connection to your gateway, which passes them to the app.

- **Publish by name, one at a time.** A hostname you haven't listed leads nowhere. The API server, the registry, Key Vault and Postgres are never on the list.
- **Run two pods**, on different nodes, so an upgrade doesn't take your site down.
- **Fence them in.** A network policy lets `cloudflared` reach the gateway and nothing else in the cluster. It is the one pod that strangers' traffic passes through.
- **The tunnel's token is a secret** like any other: in Key Vault, copied in by External Secrets. Whoever has it can run your tunnel.
- **Not everything public is for everyone.** Cloudflare Access can ask for a sign-in before a request gets anywhere near your cluster, which suits partners and contractors who will never be on your tailnet.

Know the trade: Cloudflare ends the HTTPS connection, so **it can read the traffic** that passes through. For a public website that is usually fine. For health records or payments, ask your security team first. If the answer is no, use Azure's own front door or a public gateway in a separate subnet.

Two doors, then, and they never meet. **Tailscale is for running the platform, Cloudflare is for using the apps.** Being a visitor gets you no closer to `kubectl`.

---

## 7. The Part Everyone Trips Over: DNS

The routes work, and the registry still says your address is not allowed. Your laptop asked public DNS for the registry, got its *public* address, and was turned away at the door you closed.

![Which DNS answers for the API server, the registry, and Postgres and Key Vault](/private-aks/dns.svg)

**The API server** has an easy way out. AKS can publish its *name* in public DNS, pointing at the *private* address. Anyone can learn that you own some `10.x` address, and nobody outside can connect to it. If your security team dislikes that, treat it like the registry.

**The registry** needs *split DNS*: Tailscale sends just its names to Azure's own DNS server, through the router. Azure's DNS only answers from inside a VNet, which is why the router announces it. There are four names, not one: the registry, a second host for the image layers, and a `privatelink` alias for each. Forget one and you can get a login that works and a push that doesn't.

**Postgres and Key Vault** need nothing. Only pods look them up, and they already get the private answer.

**Public apps** are the easy ones: ordinary public records at Cloudflare that point at the tunnel, not at you.

---

## What It Costs

Roughly, at pay-as-you-go list prices in Sweden Central, December 2026:

| Item | ≈ USD a month |
|---|---|
| Two small nodes (2 vCPU each) | 160 |
| Router VM (2 vCPU) | 75 |
| A small Postgres with 32 GB | 70 |
| Registry, Premium, with its private endpoint | 57 |
| NAT gateway and its address | 37 |
| The API server's internal load balancer | 18 |
| One Key Vault with its private endpoint | 7 |
| Cloudflare Tunnel | 0 |
| **Total** | **~425** |

The router is the silly one: 75 dollars to forward packets. A small burstable VM is enough for it. Stopping the cluster, the database and the router at night helps too, but the registry, the NAT gateway, the load balancer and the endpoints bill around the clock.

A second cluster is cheaper than the first, because the registry, the router and the NAT gateway can be shared.

---

## Things That Will Bite You

- **The route is there, but nothing connects.** The router joined before the policy was saved, so its routes are still waiting for approval.
- **macOS ignores split DNS.** With a DNS server set by hand on the Wi-Fi, macOS may keep asking that one.
- **The API server's name doesn't resolve at home.** Some home routers refuse public names that point at private addresses. Look for "DNS rebind protection".
- **A second router in another VNet.** Two routers that announce Azure's DNS address become a failover pair, so every question lands in *one* of the VNets. Run a small DNS forwarder on the second router instead.
- **Big uploads fail on the public side.** Cloudflare limits the size of a request, depending on your plan. Send large files straight to storage instead.
- **The side door.** Azure can run `kubectl` commands for you without any VPN. That is a lifesaver when Tailscale is down, and a way in for anyone with the right Azure role. Know who that is, or switch it off.

---

## Summary: The Shape of It

1. One VNet, five small subnets, a NAT gateway as the only way out
2. AKS with its API server in your subnet, Entra ID sign-in, no local admin
3. A Tailscale router without a public IP: one group, a few addresses, two ports
4. A registry that people push to and nodes pull from, over one private endpoint
5. A key vault per app: apps read with their own identity, people write as themselves
6. Postgres in its own subnet, tokens instead of passwords
7. A Cloudflare Tunnel for the apps you publish, and only those
8. Split DNS for the registry, and nothing else
9. Three separate checks between a laptop and the data

Two ways in, both dialled from the inside. Scan the whole thing from the internet and there is nothing there to answer.
