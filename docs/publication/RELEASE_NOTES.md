# Forever Mage Procs 0.5.2 — Beta

**AI disclosure: All project-specific source code was generated exclusively by AI, following the maintainer's instructions.** Documentation and the project icon were also AI-generated. The addon itself does not run an AI model.

## Fix

- The **Arcane Blast** icon could show unrelated self-applied auras, such as the rested or soul mode icon, next to the wings. It now ignores self-applied debuffs lasting longer than 20 seconds, which includes those permanent auras; Arcane Blast lasts 18 seconds.
- If the client refuses a stack icon, only that icon stays hidden and a chat message explains why; the wings and the other icon keep working.

## Included since 0.5.1

- **Forever Frost Alert is now Forever Mage Procs.** Same addon, same `ForeverIcyVeins` folder: your settings carry over.
- One settings tab each for **Wings**, **Heating Up** and **Arcane Blast**, each with a show/hide checkbox, its own transparency, size and position.
- **Preview** shows all enabled displays together.

**Compatibility:** WoW Forever 1.60.1, interface 16001. Extract the `ForeverIcyVeins` folder into `_forever_/Interface/AddOns/` and enable **Forever Mage Procs**. Restart WoW after updating.

**Download:** `ForeverMageProcs-0.5.2-forever.zip` is the installable addon. The `.sha256` file is its checksum. GitHub's automatic source archives are for development.

**Beta status:** automated Lua/API-contract tests do not replace in-game testing.

[Report an issue](https://github.com/1nd1v1d/Forever_Mage_Procs/issues) with your client build, `/fiv status` output and reproduction steps.
