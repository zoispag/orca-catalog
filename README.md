# zoispag's Orca plugins

An [Orca](https://github.com/stablyai/orca) plugin catalog. Add it once and Orca keeps the
plugins below up to date:

Settings → Plugins → ⋯ → **Catalog sources…** → add `https://github.com/zoispag/orca-catalog.git`

| Plugin | What it does |
|---|---|
| [CLI Auth Status](https://github.com/zoispag/orca-cli-auth) | See which CLIs with expiring sessions (AWS SSO, Teleport, gcloud, Azure, Kubernetes, …) are logged in, and log in with one click. |

Each release is pinned to a commit and a content hash. Releases are added with
`orca plugin release-entry .` in the plugin's repo, never by hand.
