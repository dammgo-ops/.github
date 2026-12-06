# dammgo ops — Organization Profile Repository (`.github`)

> [!ABSTRACT]
> This repository (`dammgo-ops/.github`) serves as the administrative and identity root for the **dammgo ops** organization on GitHub ([github.com/dammgo-ops](https://github.com/dammgo-ops)).

In accordance with GitHub's organization profile convention, this repository separates two distinct surfaces:

- **`profile/README.md`**: The public organization profile rendered on the homepage of [github.com/dammgo-ops](https://github.com/dammgo-ops).
- **`README.md`** *(this file)*: The technical repository documentation for engineers, auditors, and autonomous agents inspecting the `.github` infrastructure.

---

## 01. Repository Topology

```text
dammgo-ops/.github (local: dammgo-ops-github-profile/)
├── profile/
│   ├── assets/
│   │   └── logo.svg          # Vector organization wordmark (telemetry-emerald #10B981 accent)
│   └── README.md             # Public organization profile rendered on GitHub
├── .fcg/                     # Fractal Cognitive Governance (ZTAA topology)
│   ├── routing.json          # Domain routing and parent constraints (dammgo-ops)
│   └── contracts/            # Signed agent contracts
├── CHANGELOG.md              # Release and structural change history
├── README.md                 # Technical repository overview (this file)
└── .gitignore
```

## 02. Identity & Design Standards

- **Clinical Sobriety:** Public surfaces follow the *Engineering Longevity* standard—clean, structured Markdown without badge clutter or transient marketing copy.
- **Vector-First Brand Mark:** `profile/assets/logo.svg` uses standalone outlined `<path>` geometry with telemetry-emerald (`#10B981`) accenting and zero external font dependencies.
- **Deliberate Surface Exposure:** Internal servers, vaults, and hardware bridges remain private by default; public surfaces expose only institutional identity and hardened operational tooling when ready.

## 03. Governance (FCG / ZTAA)

This repository includes an `.fcg/` matrix conforming to **Fractal Cognitive Governance (FCG v1.0)**:

- **Logical Identity:** `domain_id: "dammgo-ops-github-profile"`, `domain_type: "project"`, with `requires_parent: "dammgo-ops"` defined in [`.fcg/routing.json`](./.fcg/routing.json).
- **Zero-Trust Agentic Architecture (ZTAA):** Structural mutations and compliance checks are mediated by scoped subordinate contracts (`fcg_topologist_01` and `fcg_compliance_auditor_01`).

---

*Engineered by **dammgo ops** — Engineering Longevity.*
