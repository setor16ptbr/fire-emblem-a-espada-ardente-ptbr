![Fire Emblem: A Espada Ardente · Tradução PT-BR · Setor 16](docs/img/capa.png)

# Fire Emblem: A Espada Ardente (PT-BR)

Tradução de **Fire Emblem** (Game Boy Advance, Nintendo e Intelligent Systems,
2003), o sétimo da série, conhecido como **The Blazing Blade** (*Rekka no Ken*),
para o português do Brasil. Feita pelo **Setor 16**.

No Japão o jogo tem o subtítulo 烈火の剣 (*Rekka no Ken*), que se perdeu quando ele se
tornou o primeiro Fire Emblem lançado no Ocidente. **A Espada Ardente** traz esse nome de
volta. A plaquinha da tela-título é a da versão japonesa: o desenho continuava guardado,
sem uso, dentro da ROM americana, e voltou ao lugar com o nome em português.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

> **Aviso:** O jogo ainda não foi zerado do começo ao fim com a tradução, e as funções locais da Arena Link não foram testadas por completo: falta a batalha por cabo entre dois aparelhos. Qualquer bug, é só avisar: [abra uma issue](../../issues).

O pacote traz o patch em BPS, o `LEIAME.txt` com todas as instruções e alguns
prints. Nenhum arquivo do jogo é distribuído: você aplica o patch na sua própria
ROM americana.

## O que foi traduzido

- Todo o texto do jogo, 4.926 mensagens: os modos da Lyn, do Eliwood e do Hector,
  conversas de apoio, finais, tutoriais, menus, itens, armas, classes, descrições,
  janelas de ajuda e mensagens de batalha.
- O texto foi comparado com o japonês e o inglês; o que só existe na versão
  americana veio do inglês. O japonês decide os fatos; o tom das falas acompanha as
  duas versões.
- Gráficos com texto: tela-título, menus, títulos de capítulo, faixas de turno,
  status, preparação, batalha, apoios, Sala de Som, Arena Link, resultado, fim de
  jogo e as legendas da abertura.
- A fonte ganhou acentos e cedilha, também em maiúsculas.
- As armas que existem no Fire Emblem Heroes, o único jogo da série com tradução
  oficial em português do Brasil, seguem o nome dele. Os nomes são os mesmos da
  nossa tradução de [A Espada do Selo](https://github.com/setor16ptbr/fire-emblem-a-espada-do-selo-ptbr).
- As classes têm forma feminina: Rebecca é Arqueira, Nino é Maga.

As decisões de tradução estão na seção 5 do [LEIAME.txt](LEIAME.txt).

## Prints

| | | |
|:---:|:---:|:---:|
| ![Tela-título](docs/img/prints/01-titulo.png)<br>Tela-título | ![Diálogo](docs/img/prints/03-dialogo.png)<br>Diálogo | ![Mapa](docs/img/prints/04-mapa.png)<br>Mapa |
| ![Previsão de combate](docs/img/prints/05-previsao.png)<br>Previsão de combate | ![Batalha](docs/img/prints/06-batalha.png)<br>Batalha | ![Dados da unidade](docs/img/prints/08-status.png)<br>Dados da unidade |
| ![Faixa de turno](docs/img/prints/07-turno.png)<br>Faixa de turno | ![Título de capítulo](docs/img/prints/10-capitulo.png)<br>Título de capítulo | ![Final dos personagens](docs/img/prints/12-final.png)<br>Final dos personagens |

Os 12 prints estão em [docs/img/prints](docs/img/prints).

## Como aplicar

Você precisa da ROM americana **Fire Emblem (USA, Australia)**, sem nenhum patch:

| | CRC32 | SHA-1 |
|---|---|---|
| Original (`.gba`, 16.777.216 bytes) | `2A524221` | `c735fdbb9e8abe19e0c6a44708df19acc962e204` |
| Traduzida v0.9.20 (33.554.432 bytes) | `21956280` | `7af2fb1ede14289fbad4e59a06f6ddce693ee349` |

Aplique o `.bps` com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
(no navegador) ou o Flips. As ROMs europeia e japonesa **não** servem. O passo a
passo está no LEIAME.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Muse:** preparação dos roteiros e primeira versão da tradução, em lotes, com
  a primeira revisão contra o japonês.
- **Claude (Anthropic):** releitura e reescrita do texto com japonês, inglês e
  português lado a lado; ferramentas, montagem do patch e testes em emulador;
  gráficos montados com as letras originais do jogo.
- **Gemini:** cinco letreiros ("RESULTADO", os dois "Novo nível!", "Modo de Jogo" e as
  letras da plaquinha do título), gerados a partir do gráfico original e convertidos
  para o jogo.
- **Direção e revisão humana (Epion, Setor 16):** decisões de nomes, tom e
  tratamento, correções no texto e testes jogando.

O começo de cada capítulo abriu em emulador; nenhum dos três modos foi jogado até o
fim. Qualquer bug, é só avisar:
[abra uma issue](../../issues) dizendo onde foi e, se
puder, com um print.

## Créditos

- **Epion (Setor 16):** tradução, direção do projeto, revisão e testes.
- **7ucina (fireemblem7u) e MokhaLeee (FireEmblem7J):** decompilações usadas como
  referência técnica e do roteiro japonês. O patch não usa código delas.

A tradução foi feita do zero: nenhum texto, fonte ou gráfico de traduções
anteriores foi usado.

O conteúdo próprio deste repositório está sob a [licença MIT](LICENSE).
Fire Emblem e todo o conteúdo do jogo pertencem aos seus donos (Nintendo e
Intelligent Systems). Esta é uma tradução de fã, sem fins lucrativos e sem
relação com eles.

---

### English

Brazilian Portuguese translation of *Fire Emblem: The Blazing Blade* (Game Boy
Advance) by Setor 16, released as *A Espada Ardente*. The Japanese title plaque, left
unused in the American ROM, is back on the title screen with the Portuguese name. The text was checked against both the Japanese and the
American scripts; the in-game graphics were redone in Portuguese. Download the BPS
patch from [Releases](../../releases/latest) and apply it to the clean American ROM
*Fire Emblem (USA, Australia)* (CRC32 `2A524221`). Made with AI assistance (Muse,
Claude and Gemini) under human direction and review. The game has not been beaten from start to finish with the patch yet, and the local Link Arena features have not been fully tested (link cable battles between two consoles are still untested). No game data is
included.
