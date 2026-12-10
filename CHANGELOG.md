# Changelog

## [2.0.0](https://github.com/zyx1121/agent-template/compare/v2.0.0...v2.0.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* run guest turns under a separate uid ([#31](https://github.com/zyx1121/agent-template/issues/31)) (#34)
* Python package, deploy/install.sh and kitbash.yaml are gone; deploy with compose.yaml.

### Features

* add NO_REPLY sentinel for silent scheduled turns ([#4](https://github.com/zyx1121/agent-template/issues/4)) ([7ac6135](https://github.com/zyx1121/agent-template/commit/7ac613566989c76c792d400322c8ef8e6820b32b))
* AGENT_EFFORT pins Claude Code's reasoning effort ([#18](https://github.com/zyx1121/agent-template/issues/18)) ([8ce8a28](https://github.com/zyx1121/agent-template/commit/8ce8a288b64d4369f8f12f8d9792d45b8e74bb29))
* **claude:** classify turn failures (usage-limit / auth / transient / generic) ([#12](https://github.com/zyx1121/agent-template/issues/12)) ([7cf86a6](https://github.com/zyx1121/agent-template/commit/7cf86a6404783293ef73924b33d1984c4710db9f))
* group support — allowlist + @-mention gate, per-chat session, sender tagging ([4b3e9cb](https://github.com/zyx1121/agent-template/commit/4b3e9cb3d7339addbc799fb84df495646c47bdcb))
* **guest:** refuse guest turns when AGENT_GUEST_UID is unset ([#46](https://github.com/zyx1121/agent-template/issues/46)) ([5186f01](https://github.com/zyx1121/agent-template/commit/5186f016185e422f8a3f23d5e6c5d50c7e88d6d7))
* **handlers:** thread Telegram reply/quote context into the turn prompt ([#10](https://github.com/zyx1121/agent-template/issues/10)) ([a21ac8c](https://github.com/zyx1121/agent-template/commit/a21ac8ce365a202c2a1d142f900dc46cae3b3410))
* **handlers:** typing indicator for real incoming messages ([#6](https://github.com/zyx1121/agent-template/issues/6)) ([ef82340](https://github.com/zyx1121/agent-template/commit/ef82340b394627b635e0cdeca55b6d1dc245f02a))
* minimal Telegram-to-Claude agent skeleton (GitHub template) ([08bc346](https://github.com/zyx1121/agent-template/commit/08bc34692e3be4acf425bb9b8260a3a9812e135c))
* optional mcp-config.json mounts extra MCP servers into every turn ([0f45906](https://github.com/zyx1121/agent-template/commit/0f45906082d477d2562905ff827e0ed702109bc4))
* persistent scheduling via bot JobQueue + builtin schedule MCP server ([#2](https://github.com/zyx1121/agent-template/issues/2)) ([fcb1627](https://github.com/zyx1121/agent-template/commit/fcb162724d5cf4ca713390b75ff6b61aaf093b73))
* reaction ack — random emoji on receipt, 👍/👎 on outcome ([236de8b](https://github.com/zyx1121/agent-template/commit/236de8b19dec10c1f069d7b802dcf5a739073563))
* render GFM tables as monospace blocks, add italic support ([9532e1d](https://github.com/zyx1121/agent-template/commit/9532e1d3bbcd86fb8c0c0c1f31df6e4769e62e78))
* rewrite in TypeScript and ship as a Docker image ([#17](https://github.com/zyx1121/agent-template/issues/17)) ([6ee4c81](https://github.com/zyx1121/agent-template/commit/6ee4c81de32c5f925cb0b6a990900e65eae1caa6))
* run guest turns under a separate uid ([#31](https://github.com/zyx1121/agent-template/issues/31)) ([#34](https://github.com/zyx1121/agent-template/issues/34)) ([3455007](https://github.com/zyx1121/agent-template/commit/34550074350259e16ddd86b6a7289a52584e8ad8))
* sync media send/receive + live progress bubble + hardening from agent-mtk ([ee56376](https://github.com/zyx1121/agent-template/commit/ee563766ba16a38af3e14f44de8750bcd1882b48))
* update Claude Code between turns ([#20](https://github.com/zyx1121/agent-template/issues/20)) ([65ad0c3](https://github.com/zyx1121/agent-template/commit/65ad0c3a3eb12dfe63b3f0a6ee82d68037cb4361))


### Bug fixes

* **attachments:** refuse a directory left at the final attachment name ([#88](https://github.com/zyx1121/agent-template/issues/88)) ([5dc839a](https://github.com/zyx1121/agent-template/commit/5dc839ae6072b3c9abdd59a131139e5532f13348))
* **bot:** keep guest turns working when the guest outbox cannot be cleaned ([#82](https://github.com/zyx1121/agent-template/issues/82)) ([35fd1b4](https://github.com/zyx1121/agent-template/commit/35fd1b4d539c5d9c556e947b3f106a10bd3886d9))
* **bot:** refuse non-directory chat dirs and write attachments exclusively ([#81](https://github.com/zyx1121/agent-template/issues/81)) ([2714981](https://github.com/zyx1121/agent-template/commit/271498126e422ed4093b03b3c210c827e31d7687))
* **claude:** surface the real turn-failure reason; handle usage limits ([#11](https://github.com/zyx1121/agent-template/issues/11)) ([7a5d6a1](https://github.com/zyx1121/agent-template/commit/7a5d6a15b98b7d23d3bb85097016ef2308bbfef3))
* clean up 3 non-blocking review issues (public fixtures, .DS_Store, once-schedule multi-fire) ([#5](https://github.com/zyx1121/agent-template/issues/5)) ([3f07498](https://github.com/zyx1121/agent-template/commit/3f07498ac389abc45dee657bb5f44a593121c7c0))
* **deploy:** let in-flight claude turns survive a service restart ([#9](https://github.com/zyx1121/agent-template/issues/9)) ([9155c79](https://github.com/zyx1121/agent-template/commit/9155c7994b53309c79bb53fe2cd0ee8e72efca1e))
* **deploy:** unit Description reflects actual capabilities and display name ([#8](https://github.com/zyx1121/agent-template/issues/8)) ([2423974](https://github.com/zyx1121/agent-template/commit/24239744d5399bb5285ac3311aaa85620d533abd))
* **entrypoint:** close run/ entries whose names start with two dots ([#53](https://github.com/zyx1121/agent-template/issues/53)) ([d090d17](https://github.com/zyx1121/agent-template/commit/d090d17d9e0fde552ab032daa0c2d236709d0e4a))
* **entrypoint:** drop planted links under run/guest/telegram on start ([#80](https://github.com/zyx1121/agent-template/issues/80)) ([a205fc9](https://github.com/zyx1121/agent-template/commit/a205fc99e525e9ddf88fa42c77d62e650d25437b))
* **entrypoint:** owner-state loop must not follow symlinks or shared inodes ([#65](https://github.com/zyx1121/agent-template/issues/65)) ([7f39506](https://github.com/zyx1121/agent-template/commit/7f395063492c0350e5e1715f9a2ef581ea14c28b))
* **entrypoint:** refuse symlinks and non-directories under run/guest ([#43](https://github.com/zyx1121/agent-template/issues/43)) ([b7565ee](https://github.com/zyx1121/agent-template/commit/b7565eeb047a6b12484e8f16d66f63eacea6323c))
* **entrypoint:** refuse to start with no command ([#61](https://github.com/zyx1121/agent-template/issues/61)) ([1eef8f0](https://github.com/zyx1121/agent-template/commit/1eef8f0a29b22f6c25c08c9c467585191aa47ffd))
* **entrypoint:** remove symlinks at the top of run/ on startup ([#83](https://github.com/zyx1121/agent-template/issues/83)) ([156a735](https://github.com/zyx1121/agent-template/commit/156a735ce04846fd6fbad028e63cb952fd3cdb19))
* **entrypoint:** use a root-only PATH until setpriv ([#44](https://github.com/zyx1121/agent-template/issues/44)) ([6a9c9ed](https://github.com/zyx1121/agent-template/commit/6a9c9ed532e825e771db27ef07aef3cef53da807))
* **guest:** empty run/guest/mcp on start and never write through a link ([#60](https://github.com/zyx1121/agent-template/issues/60)) ([90af6d8](https://github.com/zyx1121/agent-template/commit/90af6d833f980a7d9c0fc38d0614841c3fe51b4f))
* **guest:** keep the guest work dir usable after chmod 700 ([#42](https://github.com/zyx1121/agent-template/issues/42)) ([b7e6109](https://github.com/zyx1121/agent-template/commit/b7e6109f2b981a54a674ffdbf0573c7cdb988ad7))
* honor NO_REPLY sentinel when model pads prose before it ([#7](https://github.com/zyx1121/agent-template/issues/7)) ([dcd1b22](https://github.com/zyx1121/agent-template/commit/dcd1b2271db7a18b36901e7e2c7fd70b0b3ceef0))
* keep owner MCP servers and logins out of other people's group turns ([#30](https://github.com/zyx1121/agent-template/issues/30)) ([c17ed80](https://github.com/zyx1121/agent-template/commit/c17ed8044ebfb1edc975fe1e22b925c72fa0a187)), closes [#21](https://github.com/zyx1121/agent-template/issues/21)
* log short getUpdates outages at INFO, WARN after 5 minutes ([#23](https://github.com/zyx1121/agent-template/issues/23)) ([e6638ce](https://github.com/zyx1121/agent-template/commit/e6638cec21e188e7454c9d4e1078c406d8252aee)), closes [#22](https://github.com/zyx1121/agent-template/issues/22)
* **release:** publish the major image tag and test the guest gates at their entry points ([#51](https://github.com/zyx1121/agent-template/issues/51)) ([a1597cc](https://github.com/zyx1121/agent-template/commit/a1597cc64072fbd8fd14fe0f28afb244b1b57284))
* render GFM tables as a bullet list instead of a monospace grid ([0e03765](https://github.com/zyx1121/agent-template/commit/0e037656b77c65cc895b3aca82e41aaa75b9e68e))
* **schedules:** bound readRegular while reading ([#45](https://github.com/zyx1121/agent-template/issues/45)) ([26ce221](https://github.com/zyx1121/agent-template/commit/26ce2214aee995b1583b4e9dcc061a3b06ba96bf))
* settings.home resolves inside .venv, not the repo, under --no-editable installs ([9eb4299](https://github.com/zyx1121/agent-template/commit/9eb429921c88524e1eb5fbda2673d06004936b63))


### Continuous integration

* align with the house repo standard ([#90](https://github.com/zyx1121/agent-template/issues/90)) ([3132a86](https://github.com/zyx1121/agent-template/commit/3132a864d02486588550952052403b34287de4a7))
