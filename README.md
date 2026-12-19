# Dragon Warrior VII (PT-BR)

Tradução completa de **Dragon Warrior VII** (PlayStation, Enix, 2001) para o português do Brasil, nos dois discos da versão americana. Tradução: **ZoomieBRA**.

**[Baixar a versão mais recente (Releases)](../../releases/latest)**

O pacote traz os patches dos dois discos em PPF 3.0, o `LEIAME.txt` com todas as instruções e alguns prints. Nenhum arquivo do jogo é distribuído: você aplica o patch na sua própria imagem do disco.

<p align="center">
  <img src="docs/img/01_menu_inicial.png" width="45%">
  <img src="docs/img/02_igreja.png" width="45%">
  <img src="docs/img/04_batalha.png" width="45%">
  <img src="docs/img/05_magias.jpg" width="45%">
</p>

## O que foi traduzido

- Todos os diálogos dos dois discos: 2.157 blocos de texto, cerca de 45 mil falas.
- Mensagens de batalha: ataques, magias, estados, vitória e as piadas do Bufão.
- Menus, itens, sistema, lojas, igreja, banco, cassino, pousada, Templo de Dharma, Rei das Medalhas, Ranking, Deusa dos Nomes e a cidade dos imigrantes.
- Classes (Guerreiro, Mago, Clérigo, Sábio...) e magias e técnicas (Cura, MegaCura, Retorno, Saída, Chama...), nos menus e nas falas.
- Fonte com acentos, cedilha e til.
- Legendas em português no vídeo de abertura.

Os nomes seguem a versão de PS1. Ficam em inglês de propósito os nomes de monstros, alguns nomes de lugares abreviados e os menus de depuração, que não aparecem no jogo normal.

## Como aplicar

Você precisa da imagem americana **Dragon Warrior VII (USA)** [SLUS-01206 / SLUS-01346], em .bin/.cue (MODE2/2352, uma faixa por disco):

| Imagem | Tamanho | CRC32 | SHA-1 |
|---|---|---|---|
| Disco 1 original | 711.567.024 bytes | 64367925 | 56f04f8c54f8620ae608210bd35c7dc94d8d9559 |
| Disco 1 traduzido v1.0 | 711.567.024 bytes | 54D66E5F | 7e4b52302a5959e2fd82dab8438aa8cd6186631b |
| Disco 2 original | 676.816.224 bytes | 3042529C | 578fb7911990ff95ca43bc8f3f57f0f04d3f9ef4 |
| Disco 2 traduzido v1.0 | 676.816.224 bytes | B48914DA | a5d36d48ad93b3add8df618ca125386028e330de |

Aplique cada `.ppf` no `.bin` do seu disco com o [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) (no navegador) ou o PPF-O-Matic. Depois use o `.cue` original apontando para o `.bin` com o patch. O passo a passo está no `LEIAME.txt`.

Os saves de cartão de memória da versão em inglês continuam funcionando. Save states de emulador feitos antes do patch podem mostrar texto misturado.

## Uso de inteligência artificial

A tradução foi feita com ajuda de IA, sob direção e revisão humana:

- **Claude**: ferramentas e engenharia reversa (texto comprimido, fonte, ponteiros, menus no executável, montagem dos discos), tradução e revisão em lotes, conferência de largura das linhas.
- **Revisão humana (ZoomieBRA)**: decisões de tradução, glossário, revisão e testes no emulador.

A revisão em jogo não é total: o jogo ainda não foi zerado com a tradução. Achou um erro? [Abra uma issue](../../issues) dizendo onde foi e, se puder, com um print.

## Créditos

- **ZoomieBRA**: tradução, revisão e testes. Mais projetos: https://github.com/zoomiebra?tab=projects
- Agradecimentos: Stenzek e colaboradores (DuckStation).

O conteúdo próprio deste repositório está sob a licença MIT. Dragon Warrior VII e todo o seu conteúdo pertencem à Square Enix. Esta é uma tradução de fã, sem fins lucrativos e sem relação com a Square Enix.

## English

A complete Brazilian Portuguese translation of **Dragon Warrior VII** (PS1, USA, both discs), by ZoomieBRA. Download the PPF patches from Releases and apply them to the USA discs (Disc 1 CRC32 64367925, Disc 2 CRC32 3042529C). Made with AI assistance (Claude for tools, translation and review batches) under human direction and review; the in-game review is not complete yet. No game data is included.
