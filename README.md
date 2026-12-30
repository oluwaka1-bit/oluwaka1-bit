<img align="right" width="180" src="avatar.png" alt="Kayode Akinrinade" />

# Kayode Akinrinade

> Cybersecurity professional building private, self-hosted AI at home.

I build AI systems that run on hardware I own, in a house I control, on data that never has to leave the building to be useful. My territory is local LLMs, retrieval over my own knowledge, agents that do real work, and the security engineering that has to wrap all three before any of it is safe to trust.

That combination — capability and containment, built together instead of one after the other — is the thread through everything below. Most of these projects started as a refusal: a refusal to rent back my own notes from a cloud, to let an agent act on my machines without a gate I designed, or to accept "the model said so" as a substitute for a check I could audit. Each one ended as a working system, and each one taught me something I now build into the next.

A note on how this page is written: these are descriptions of engineering work, not an operations manual. Anything that touches the security of a live environment is described the way I'd describe it in a postmortem — what the problem was, what I built, what it proved — with the operational detail left where it belongs, offline.

---

## Built at home

Systems I designed and built for my own house, on my own hardware. They are written up here as completed engineering work and the lessons that came out of it.

### Homelab Sentinel

I built a security monitoring layer for my homelab because the network a person actually lives on deserves the same seriousness as one an employer pays to defend. The work meant deciding what "worth alerting on" means in a home full of noisy devices, tuning signal out of that noise, and building the habit of treating my own infrastructure as a real defended environment rather than a hobby rack. What it proved: most security tooling fails at home not because it is weak, but because it was designed for a SOC's patience, not a person's. Monitoring you will actually read beats monitoring that is merely comprehensive.

### Local RAG + MCP Context Layer

My notes are only useful to an AI if the AI can reach them — and I was not willing to ship a lifetime of personal knowledge to someone else's cloud to make that happen. So I built local retrieval over my own material and exposed it to my agents through MCP, the standard tool interface, with a local model doing the embedding and search work in-house. The engineering lesson was that retrieval quality is a curation problem before it is a model problem: chunking, metadata, and knowing what *not* to index mattered more than which embedding model won the benchmark. It also taught me the principle I have applied in every system since: separate what an agent may read from what it may change. The first can inform it; the second can corrupt the record.

### Private AI Wiki

A private wiki, generated and maintained with AI assistance, that I built to be used rather than admired. Plenty of knowledge tools optimize for capture — getting things in. This one was designed backwards from the read: could I ask a question weeks later and get an answer grounded in what I had actually saved, with the receipts to check it? Building it taught me that a personal knowledge base is an editorial product. Structure, naming, and ruthless pruning did more for answer quality than any model upgrade I tried along the way.

### The Brain

The largest of the home systems: a private knowledge vault with a visual layer, built so that both I and my agents could work over years of accumulated notes without the vault becoming a write-anything free-for-all. Two design decisions defined it. First, the read/write boundary described above — separating what the system could draw on from what it could alter was the decision everything else hung on. Second, nothing automated became permanent on its own authority; an independent check stood between any draft and the record. I also built a visual map of the vault, because a knowledge base you cannot see the shape of is one you will slowly stop trusting. The lesson the whole system keeps teaching: the gate is not friction on top of the automation. The gate *is* the automation — everything else is just typing.

### The agent relay

Agents that can only talk are assistants. Agents that can act on real machines are infrastructure, and infrastructure needs a control plane. I built a relay so that agent work on my own computers went through approvals I controlled, with the strength of the approval scaled to the risk of the action being asked for. Building it was an exercise in graduated trust — designing, action class by action class, what an agent may do alone, what it may do only with my say-so, and what it may never do at all. It changed how I think about agent safety generally: the question is never "is this agent aligned?" in the abstract. It is "what, exactly, is this agent allowed to touch, and who decided?" If you cannot answer the second question precisely, you do not have a gate. You have a hope.

---

## Currently building

Work in progress, described at the level of the idea. None of this is presented as finished; the status markers are honest ones.

### Pinned Skills Vault `[building]`

Agent skills are a supply chain, and most people install them like one-click browser extensions. Handling them by hand taught me to treat every one as untrusted until it had earned its place — and to be suspicious of any tooling that asks me to outsource that judgment. The Vault is me productizing that discipline: one place where the skills I rely on are vetted, versioned, and accounted for, under my control end to end. It differs from the template tools out there in exactly one place: trust. A security tool whose root of trust belongs to someone else is a dependency wearing a costume; this one keeps the trust where the risk lives.

### Session Porter `[building]`

I work across multiple coding engines, and until now a session that started in one was stranded there. Porter carries a coding session from one engine to another without losing the thread: the context, the decisions, the state of the work. My version adds the thing a tool like this needs in a house like mine: a hard rule that a session gets checked for things that should never travel before it moves anywhere — transcripts contain everything I said, including, occasionally, exactly that. It is deliberately small: a converter, not a new platform.

### Relay eyes layer `[building]`

A design study that grew out of the relay build and out of studying how other builders were approaching screen-level agents. Acting through tools alone has limits, and the study was about what observation would have to prove before it earned a place in a system like mine — and what it would have to never be allowed to become. The conclusions stayed in the notebook. A study changes how I think; it changes nothing about how the relay operates.

### Session Retro Miner `[queued]`

My agent sessions generate a record of every mistake my fleet makes — and today that record evaporates. The Retro Miner will read past session transcripts and mine them for *repeated* failure patterns: the error that keeps recurring, the command shape that keeps dying, the correction I keep having to make. Its output is never an auto-edit: it produces drafts for my review, and nothing it proposes applies itself.

---

## Open source

| Repo | What it is |
| --- | --- |
| [proxmox-hardening](https://github.com/oluwaka1-bit/proxmox-hardening) | Proxmox VE hardening framework: SCAP content build, scans, targeted safe remediations, compliance validation, Ansible-orchestrated |
| [stig-rhel9-hardening](https://github.com/oluwaka1-bit/stig-rhel9-hardening) | DISA STIG compliance automation for RHEL 9: OpenSCAP scan and remediation, reports, rollback guidance |
| [pm-hardening2](https://github.com/oluwaka1-bit/pm-hardening2) | RHEL 8 DISA STIG baseline scan (OpenSCAP) with a custom tailoring |
| [proxmox-readonly-mcp](https://github.com/oluwaka1-bit/proxmox-readonly-mcp) | Read-only Proxmox MCP server with a fictional demo and an opt-in HTTPS adapter |
| [pickup](https://github.com/oluwaka1-bit/pickup) | An agent skill for resuming project work from a verified handoff |
| [oluwainfinite-publish](https://github.com/oluwaka1-bit/oluwainfinite-publish) | Sanitized static releases of oluwainfinite.dev |

---

Full project write-ups live at [oluwainfinite.dev](https://oluwainfinite.dev).
