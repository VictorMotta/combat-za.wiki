# Configuração do servidor

O equilíbrio da batalha é do **servidor** (num mundo de um jogador só, do seu próprio jogo), no arquivo
`config/cobblemon_combat_za.json`. Ele é criado ao abrir pela primeira vez, com um comentário explicando cada opção, e um arquivo antigo
ganha as opções novas sozinho. Depois de editar: `/combatza recarregar` (operador) ou reinicie.

| Opção | Padrão | O que faz |
|---|---|---|
| `danoDoSelvagem` | `0.75` | A parte do dano normal (o dos jogos) que os golpes dos selvagens tiram dos Pokémon dos jogadores (de 0 a 5) |
| `danoDosSeusPokemon` | `1.0` | O mesmo para os golpes dos Pokémon dos jogadores nos selvagens (de 0 a 5) |
| `danoNoJogador` | `"pouco"` | O dano dos golpes dos selvagens em você: `"pouco"` (a metade) ou `"monstro"` (como um monstro do Minecraft do nível dele). Também `/combatza dano pouco` e `/combatza dano monstro` |
| `chanceDeMirarEmVoce` | `0.2` | Com um Pokémon seu fora, a chance (de 0 a 1) de um golpe de longe do selvagem ir em você |
| `alcanceDaVisaoDeDia` | `10` | Até quantos blocos o selvagem te vê de frente, de dia (de 1 a 64) |
| `alcanceDaVisaoDeNoite` | `6` | O mesmo, à noite |
| `segundosParaNotar` | `3` | Quantos segundos te vendo para te notar (agachado, o dobro; de 0.25 a 60) |
| `raivaParaAtacar` | `120` | A raiva para atacar sozinho depois de te notar (vem da natureza, do nível, dos atributos e do escuro; dá de 0 a uns 170). Menos = mais selvagens atacam |
| `nivelParaAtacarSozinho` | `25` | Abaixo deste nível, nenhum selvagem ataca sozinho |
| `segundosEntreItens` | `5` | Na batalha, quantos segundos esperar entre dois itens da mochila (de 0 a 60) |
| `sempreAgressivos, nuncaAgressivos, sempreFogem` | `[...]` | Espécies (nome em inglês, em minúsculas) sempre agressivas, nunca agressivas ou que sempre fogem |

As escolhas de cada jogador ficam no jogo dele: o layout da HUD (`config/cobblemon_combat_za_hud.json`, menu de pausa → **Layout da
HUD**) e o tutorial (`config/cobblemon_combat_za_cliente.json`).
