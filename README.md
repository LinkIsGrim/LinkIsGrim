### Hi, I'm Grim

Platform and data connectivity engineer. I work on Go and Java data drivers that speak Apache Arrow, plus the Kubernetes, CI/CD, and observability around them. In my spare time I write Rust and mod games.

**Data & infrastructure**

- [adbc-drivers/snowflake](https://github.com/adbc-drivers/snowflake/pulls?q=is%3Apr+author%3ALinkIsGrim): performance and correctness fixes for the Snowflake ADBC driver: [single-pass JSON chunk decoding](https://github.com/adbc-drivers/snowflake/pull/240), [session param race in `Database.Open`](https://github.com/adbc-drivers/snowflake/pull/212), [context propagation](https://github.com/adbc-drivers/snowflake/pull/230), [ingest COPY on a live context](https://github.com/adbc-drivers/snowflake/pull/220), [allocator correctness](https://github.com/adbc-drivers/snowflake/pull/234)
- [confluentinc/confluent-kafka-go](https://github.com/confluentinc/confluent-kafka-go/pull/1634): restoring `CGO_ENABLED=0` builds (open)
- [skua-international/magpie](https://github.com/skua-international/magpie): Kubernetes-native orchestration for Arma 3 dedicated servers, in Rust and Go. CRD-driven reconcilers, ConnectRPC services, its own OAuth2/Steam OpenID identity broker, and a custom CSI driver that loop-mounts a growable btrfs blob per node, so every server pod gets a fresh copy-on-write snapshot of shared mod content on any host filesystem.

**Arma 3** (maintainer of ACE3 and HEMTT)

- [ACE3](https://github.com/acemod/ACE3/pulls?q=is%3Apr+author%3ALinkIsGrim+is%3Amerged): maintainer, 200+ merged PRs
- [HEMTT](https://github.com/BrettMayson/HEMTT/pulls?q=is%3Apr+author%3ALinkIsGrim+is%3Amerged): maintainer; SQF lints and language server work, in Rust
- [CBA_A3](https://github.com/CBATeam/CBA_A3/pulls?q=is%3Apr+author%3ALinkIsGrim+is%3Amerged): 15+ merged PRs, including performance work on per-frame handlers and string functions

**Cyberpunk 2077**

- [mo2linttricks](https://github.com/LinkIsGrim/mo2linttricks): Mod Organizer 2 plugin and MCP servers. Checks archive, TweakXL and redscript conflicts across a mod list, writes a TweakXL patch that picks each contested value explicitly, syncs profiles to GitHub, and looks up Nexus mods.
- [Link's Cyberpunk Compatibility Mod](https://github.com/LinkIsGrim/links-cyberpunk-compat): locks other mods' settings (Mod Settings, RCF and CET) to what their authors recommend for the mods I combine, and patches the small incompatibilities between them.
- [Link's Gun Integration](https://github.com/LinkIsGrim/links-gun-integration): makes Sabbath7991's gun packs behave like vanilla guns: tiers instead of iconics, Gunsensical Reloaded damage by real-world calibre, NPC and loot distribution, one shop per gun.
- [Ripperdoc Trauma Care](https://github.com/LinkIsGrim/ripperdoc-trauma-care): ripperdocs treat Dark Future's Injury condition for eddies.
- [Relic Relapse](https://github.com/LinkIsGrim/relic-relapse): Far Cry 2-style malaria for the Relic. After Playing for Time it relapses on a clock, and you hold it off with pseudoendotrizine from Vik.

**Other games**

I also mod Terraria ([Calamity multiplayer fixes](https://github.com/LinkIsGrim/CalamityMPFixes)), Project Zomboid, RimWorld, Fallout: New Vegas, and Fallout 4.

Go · Java · Rust · Apache Arrow / ADBC · Kubernetes · Helm · Kafka
