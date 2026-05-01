# Full Prompt
"[Illuminated Manuscript](https://en.wikipedia.org/wiki/Illuminated_manuscript) aesthetics, but the monks are [Arch Linux](https://en.wikipedia.org/wiki/Arch_Linux) bros."

# My Thoughts / Observations
- Will be added.

# LLM Design Rationales
## Claude Haiku-4.5 (Anthropic API)
I created **arch_monastery.html** - a template merging illuminated manuscript aesthetics with Arch Linux culture:

- **Medieval manuscript design**: Parchment background with aged gradient, gold text (#d4af37), serif typography (Crimson Text), ornamental dividers, illuminated drop caps, margin notes, decorative borders, two-column text layout, colophon footer
- **Arch Linux philosophy**: References to compilation from source, the Installation Guide as sacred text, the wiki as gospel, bleeding-edge systems, PKGBUILDs, pacman package manager, breaking changes as tests of faith
- **Gatekeeping humor**: "Have you read the wiki?" as a monastic greeting, vows that capture the Arch attitude perfectly ("when asked why not Ubuntu, I shall not murder but launch into a 45-minute lecture"), the characteristic "your system is your responsibility" ethos
- **Tonal balance**: Genuinely respectful of Arch's actual merits (excellent documentation, knowledgeable community) while satirizing the insufferability of the gatekeeping
- **Visual details**: Terminal citations styled as manuscript addendums, the blue Arch Linux brand integrated as "teachings," marginal illustrations (emojis as medieval marginalia), quote marks styled like medieval flourishes, parchment texture overlay

The piece walks a line between genuine admiration and affectionate mockery—much like how actual Arch users are viewed!
## Deepseek (Web Chat)
*Note: Using free web interface, not API — may affect model behavior/response consistency.*
#### Illuminated manuscript aesthetic:
- Parchment background (#fdf8e7), decorative corner knots (☙, ❧, ❦), gilded border with vine-like double stroke, drop shadows mimicking vellum texture.
- Uncial/Georgia serif typography, rubrication (red/orange accents), “Codex Archicorum” verses, Latin-inspired formatting.
- Monks portrayed with halos, glowing pacman glyphs as sacred symbols.
#### Arch Linux bro culture:
- Monks named “Brother KISS” (Keep It Simple), “Friar Pacman”, “Brother AUR”, “Deacon Systemd”. Creeds parody Arch principles (“-Syu is my daily matins and vespers”, “I boot faster than any Gregorian chant”).
- Glowing ᗧ··· (pacman eating dots) replaces traditional chi-rho or cross motifs.
#### Sacred vs heretical interactivity:
- “sudo pacman -Syu prayer roll” — safe update, adds log messages, animates monk cards.
- “Disobey the wiki (heresy)” — simulates partial upgrade (-Sy without -u), breaks the system (visual degradation, error messages, corrupted manuscript colors).
- “Consult wiki & repent” — fixes broken state, restores illuminated styling, mocks “chroot from live USB”.
- Dynamic log area tracks actions like a monastic chronicle, with error states in red.
#### Typography + in-jokes:
- “The First Epistle to the Noob”, “makepkg -si with trembling and awe”, “RTFW (Read The Fine Vellum)”.
- Scriptorium grid shows four monk “bros” with distinct Arch archetypes (minimalist, pacman purist, AUR explorer, systemd defender).

## Gemini 3 Flash (OpenRouter API)
#### Vellum Texture & Gold Leaf: 
The background uses a creamy `#f4e4bc` to simulate aged parchment. The gold-leaf effects (`#d4af37`) and Arch-blue shadows create a "sacred" visual hierarchy for the OS logo.
#### The "Arch" Drop Cap:
The letter 'A' is rendered in a massive, ornate Gothic font (`UnifrakturMaguntia`), acting as both a medieval initial and the Arch Linux logo.
#### Sacred Code Blocks: 
Kernel commands are treated as liturgical text—italicized, indented, and marked with a dagger symbol (`†`) to denote their "holy" nature.
#### Marginalia: 
I included emojis of a penguin (Tux), a snail (a common medieval marginalia trope), and a sword to represent the "bloat-slaying" philosophy of the user.
#### Typography Contrast: 
The mix of Blackletter (headers/initials) and Mono (body text) represents the clash between ancient tradition and modern technical precision.
#### Rubrication: 
Use of "Rubric Red" for headings and special notes follows the medieval tradition of using red ink to highlight important instructions or liturgy.
