# Server configuration

The battle balance is set by the **server** (in single player, by your own game), in the file
`config/cobblemon_combat_za.json`. It is created on the first start, with a comment explaining each option, and an older file gets the
new options by itself. After editing it, use `/combatza recarregar` (operators) or restart.

| Option | Default | What it does |
|---|---|---|
| `danoDoSelvagem` | `0.75` | Share of the usual (games') damage that wild Pokémon moves deal to players' Pokémon (0 to 5) |
| `danoDosSeusPokemon` | `1.0` | The same for players' Pokémon moves on wild Pokémon (0 to 5) |
| `danoNoJogador` | `"pouco"` | Damage of wild moves on the player: `"pouco"` (half) or `"monstro"` (like a Minecraft monster of its level). Also `/combatza dano pouco` and `/combatza dano monstro` |
| `chanceDeMirarEmVoce` | `0.2` | With a Pokémon of yours out, the chance (0 to 1) that a ranged wild move goes at you instead |
| `alcanceDaVisaoDeDia` | `10` | How many blocks away a wild Pokémon sees you from the front, by day (1 to 64) |
| `alcanceDaVisaoDeNoite` | `6` | The same, at night |
| `segundosParaNotar` | `3` | Seconds in its sight for it to notice you (crouching: double; 0.25 to 60) |
| `raivaParaAtacar` | `120` | Anger needed to attack on its own after noticing you (it comes from the nature, level, stats and darkness; about 0 to 170). Lower = more wild Pokémon attack |
| `nivelParaAtacarSozinho` | `25` | Below this level, no wild Pokémon attacks on its own |
| `segundosEntreItens` | `5` | In battle, seconds to wait between two bag items (0 to 60) |
| `sempreAgressivos, nuncaAgressivos, sempreFogem` | `[...]` | Species (English name, lowercase) that are always aggressive, never aggressive, or always run away |

Each player's own settings stay in their game: the HUD layout (`config/cobblemon_combat_za_hud.json`, pause menu → **HUD layout**)
and the tutorial (`config/cobblemon_combat_za_cliente.json`).
