# Game Dev Skills

Agent skills for Unreal Engine, developed and used while building a playable one-shot game prototype that took 10 hours.

The skills themselves are the focus of this repository. Alongside the skills, it includes screenshots and a gameplay clip of what the workflow produced, a redacted chat log as evidence of how the skills were built and used, a standalone copy of the art guide used as the visual direction, and a playable Windows prototype build.

## Skills

- [Ambitious Creative Direction](skills/ambitious-creative-direction/SKILL.md)
- [AAA RPG Production Playbook](skills/aaa-rpg-production-playbook/SKILL.md)

## Gameplay Video & Screenshots

- **First gameplay video clip:** [Watch on X](https://x.com/riley_stahura/status/2137719369992130713)

All screenshots below are unedited in-engine Unreal Engine 5.9 captures from the prototype built with these skills:

![Dusk harbour street in Unreal Engine 5.9](screenshots/01-dusk-harbour-street.png)

![Waterfront pier, shore bell, and harbour ships](screenshots/02-waterfront-pier.png)

![Enterable inn hearth interior](screenshots/03-inn-hearth-interior.png)

![Moonlit night watch with aurora and wet-cobblestone reflections](screenshots/04-moonlit-night-watch.png)

![High ridge overlook looking back over the harbour and fjord](screenshots/05-ridge-overlook.png)

## How to Use These Skills

### Prerequisites
- **Tools installed locally:** Unreal Engine 5.x, Blender, Python 3, and Visual Studio C++ build tools (Windows).
- **Hardware & tokens:** The reference 10-hour run used an RTX 4090 (24 GB VRAM), Ryzen 7 7800X3D, NVMe SSD, and a heavy multi-agent token budget. If you are testing on more modest hardware or a smaller quota, start with **Stage 1 only** (~60–90 minutes for a single flagship scene) before expanding to a full zone.
- **Model testing & portability:** Testing so far has only been done with **Astra 6.3** (builder) and **Neon** (creative director). My expectation is that output would likely be worse without using Astra as the builder, though I have not tested other pairings yet—the skills are portable enough to test with any combination of models (map Neon to your reviewer/orchestrator agent and Astra to your coding/builder agent, or run a single builder agent while you act as Creative Director).
- **Generated scripts note:** Helper script names mentioned inside the playbook (`bake.py`, `user_edits.py`, `playtest.py`, etc.) are architectural patterns from the reference run for your agent to build in its own project—they are not pre-bundled in this repository.

### Quickstart
1. Copy `skills/ambitious-creative-direction` and `skills/aaa-rpg-production-playbook` into your coding agent's skills directory (for example `.agents/skills/` or `.claude/skills/`), or point your agent directly to both `SKILL.md` files.
2. Start a fresh Unreal Engine project folder and give your **Builder** agent both skills plus [art-guides/a1-game-art-guide/README.md](art-guides/a1-game-art-guide/README.md) and one reference PNG from `art-guides/a1-game-art-guide/images/` (e.g. `images/04-Southern-Harbour.png`).
3. *(Recommended for the first 90 minutes)* Open a second **Creative Director** agent thread that can inspect the Builder's output/screenshots, load both skills there too, and tell it to prevent expectation-lowering, enforce 5-channel PBR early, audit specialist previews before first bake, and lock the opening shot around ~90 minutes so the Builder moves on to the surrounding zone. *(If using a single agent, act as the Creative Director yourself using the checklist in `ambitious-creative-direction`.)*

## Supporting Evidence & Reference

- **How the skills were built and used:** [Redacted human messages and initial responses log](chat-logs/human-messages-and-initial-responses-redacted.md) — evidence of how the skills were built, refined, and used in practice across both threads (there are hundreds of other internal messages of Astra's and Neon's reasoning that I didn't include).
- **Visual direction reference:** [A1 game art guide (standalone copy)](art-guides/a1-game-art-guide/README.md) — standalone art guide with its six bundled reference illustrations under `art-guides/a1-game-art-guide/images/`.
- **Playable prototype build (Windows x64):** [GitHub Release (`v0.1-prototype`)](https://github.com/stahura/game-dev-skills/releases/tag/v0.1-prototype) — standalone Unreal Engine 5.9 Shipping build for Windows x64 with a DirectX 12 GPU (controller optional; unsigned executable, so Windows SmartScreen may prompt on first launch). **Provenance note:** this is a post-run Shipping build that includes subsequent visual and quest polish packaged later the same day, not the exact 10-hour snapshot.

### Download & Play the Windows Prototype

**Requires Windows x64** with a DirectX 12 GPU (controller optional).

1. **Download:** Click the direct link to **[Download `game-prototype-win64.zip` (1.71 GiB)](https://github.com/stahura/game-dev-skills/releases/download/v0.1-prototype/game-prototype-win64.zip)** (optional: [SHA-256 checksum](https://github.com/stahura/game-dev-skills/releases/download/v0.1-prototype/game-prototype-win64.zip.sha256) or [Release page (`v0.1-prototype`)](https://github.com/stahura/game-dev-skills/releases/tag/v0.1-prototype)).
2. **Extract everything:** Right-click `game-prototype-win64.zip` → **Extract All...** into a normal folder. Keep the entire extracted folder and its subfolders together—do not run the game from inside the ZIP preview.
3. **Launch:** Open the extracted `Ascendant - First Snow` folder and double-click **`Ascendant.exe`** (beside the `Engine` folder and `PLAY.md`). Because `Ascendant.exe` is unsigned, Windows SmartScreen may warn on first launch—choose **More info** → **Run anyway**. *(If Windows reports a missing Visual C++ runtime, run `Engine\Extras\Redist\en-us\vc_redist.x64.exe` inside the extracted folder.)*
4. **Controls:** First person with `WASD` + mouse (or an Xbox controller), `E` / `X` to interact, and `Esc` (or `Menu`) to pause and open **Controls** or **Options**. See the bundled `PLAY.md` inside the extracted folder for full controls and gameplay guidance.

## Caveats

I have made no effort to clean this up. This is as raw as possible. There are some weird animations.

Due to time and token constraints, I have not yet been able to do further evals. I just wanted to get this out for other people to test and improve.

## License

Skills, documentation, and the redacted chat log are released under the [MIT License](LICENSE). See [LICENSE](LICENSE) for notes on bundled reference images, screenshots, and third-party components inside the downloadable prototype Release archive.
