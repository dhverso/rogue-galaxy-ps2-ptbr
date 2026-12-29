![Rogue Galaxy — Tradução PT-BR](imagens/banner_v2.png)

# 🌠 Rogue Galaxy (PS2) — Tradução PT-BR

![Idioma](https://img.shields.io/badge/idioma-Portugu%C3%AAs%20(BR)-009c3b)
![Plataforma](https://img.shields.io/badge/plataforma-PlayStation%202-003791)
![Versão do jogo](https://img.shields.io/badge/vers%C3%A3o%20do%20jogo-Europa%20(PAL)-555)
![Release](https://img.shields.io/github/v/release/dhverso/rogue-galaxy-ps2-ptbr?include_prereleases&label=patch)
![Uso](https://img.shields.io/badge/uso-n%C3%A3o--comercial-c0392b)

Tradução de fã do **Rogue Galaxy** (PlayStation 2, versão europeia).
**Tradução completa para o português do Brasil**, com menus, história, legendas das cenas, conversas, missões, itens,
habilidades, inimigos, fábrica, Insectron e imagens com texto em português.

*Feita por fãs, para fãs. Gratuita, sem fins lucrativos e sem nenhuma ligação com a Sony ou a Level-5 (veja o aviso legal
no fim desta página).*

> ✅ O jogo inteiro está traduzido. Só os quadros ilustrados de tutorial ficaram em inglês (veja abaixo). Se achar algum
> problema, abra uma [issue](../../issues).

## 🖼️ Imagens

| | |
|---|---|
| ![Tela de título](imagens/fotos/06_titulo.jpg) | ![Escolha de idioma](imagens/fotos/05_idioma.jpg) |
| Tela de título | Escolha de idioma |
| ![Jaster na abertura](imagens/fotos/07_abertura.jpg) | ![Conversa em Salgin](imagens/fotos/08_conversa.jpg) |
| Jaster na abertura | Conversa em Salgin |
| ![Resultado da batalha](imagens/fotos/09_batalha.jpg) | ![Menu de aliados](imagens/fotos/10_aliados.jpg) |
| Resultado da batalha | Menu de aliados |

## 📥 Download

**[⬇️ Baixar a tradução](../../releases/latest)** (página da versão mais recente). Baixe o `RG_PTBR_(versão).zip`, que traz
o patch xdelta e o guia `LEIA-ME.txt`. Como instalar: veja **💾 Instalação** abaixo.

## 🎮 O que foi traduzido

| Parte | Cobertura |
|---|---|
| Cenas e legendas da história | 100% |
| Conversas com os personagens das cidades e do grupo | 100% |
| Menus, mensagens de batalha e sistema | 100% |
| Itens, armas, habilidades e inimigos, com descrições | 100% |
| Missões de caçador, fábrica e Insectron | 100% |
| Imagens com texto (título, menus, batalha, bússola, nomes de chefe, letreiros de lugar) | 119 texturas |

*São mais de 18 mil textos diferentes, e muitos aparecem em vários lugares do jogo.*

- **Contexto da história:** cada fala foi traduzida sabendo em que ponto da história está, quem fala com quem e o que cada
  personagem já sabe, com o texto japonês ao lado para conferir gênero, tratamento e sentido.
- **Cada personagem fala do seu jeito:** o Jaster é jovem e direto, o Simon tem um sotaque caipira e é medroso, o Steve é
  educado e um pouco vaidoso, o Zegram é cínico e debochado, a Lilika é seca e guerreira e o Jupis mistura inglês na fala.
- **Acentos e cedilha** na fonte do próprio jogo.
- **Medidas no lugar:** a largura dos textos foi medida com a tabela de letras do jogo, para caber sem cortar.
- **Glossário único:** o mesmo termo tem o mesmo nome nas falas, nos menus e nos itens.
- **Português na tela de idiomas:** com a bandeira do Brasil, no lugar do inglês. Os outros quatro idiomas continuam no
  disco.

### Alguns exemplos

- **Interface:** PV/PA no lugar de HP/AP, Nv, FOR, DEF, Barra de Ação.
- **Termos do mundo:** *Dorgenark → Dorgenarca · Desert Claw → Garra do Deserto · Star King → Rei das Estrelas · Revelation
  Flow → Fluxo de Revelação · Burning Strike → Golpe Ardente*.
- **Nomes próprios ficam:** personagens, planetas e cidades, como Jaster, Kisala, Juraika e Salgin.

## 🚫 O que não foi traduzido (de propósito)

| O quê | Por quê |
|---|---|
| Quadros ilustrados de tutorial | São imagens prontas, com o texto misturado a fotos da tela. |
| Vozes e dublagem | Ficam as vozes originais em inglês. As legendas estão em português. |
| Nomes de personagens, planetas e cidades | São nomes próprios. |
| Logotipo e copyright | Marcas registradas. |
| Algumas palavras curtas desenhadas (Slot, ALL, CPU) | Ficam como no original. |

Se encontrar outra coisa em inglês, abra uma issue.

## 💿 O que você precisa

Você precisa da sua **própria ISO** da versão **europeia** (PAL, SCES-54552). As versões americana e japonesa não servem.
**Este projeto não distribui o jogo.**

> **Nota:** a versão europeia foi escolhida porque a fonte dela já tem as letras com acento, e porque ela deixa escolher
> entre 50 e 60 Hz ao abrir o jogo.

| Arquivo esperado | Tamanho (bytes) | CRC32 | SHA-1 |
|---|---|---|---|
| Rogue Galaxy (Europe) (En,Fr,De,Es,It).iso | 8483405824 | `a074413a` | `284a216cf14d2ac51797c15246bd1a72f9ec09ef` |

Reserve cerca de **17 GB livres**, para a ISO original e a traduzida.

## 💾 Instalação

1. Baixe o `RG_PTBR_(versão).zip` na página de [Releases](../../releases) e descompacte.
2. **Faça uma cópia** da sua ISO original.
3. Aplique o patch:
   - **🪟 Windows:** abra o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher). Em *Original file*,
     escolha a **cópia** da ISO; em *XDelta patch*, o `RG_PTBR.xdelta`. Depois clique em *Apply patch* e espere: o
     arquivo é grande. O Delta Patcher grava o resultado **por cima** do arquivo escolhido, por isso use a cópia.
   - **🐧 Linux/macOS:**
     ```
     xdelta3 -d -s "Rogue Galaxy (Europe) (En,Fr,De,Es,It).iso" RG_PTBR.xdelta RG_PTBR.iso
     ```
4. (Opcional) Confira a ISO traduzida com os códigos do `LEIA-ME.txt`.
5. Abra a ISO traduzida no emulador (PCSX2, por exemplo) e escolha **Português** na tela de idiomas.

**Para atualizar** a partir de uma versão anterior, aplique o patch novo numa nova cópia da ISO **original** (nunca numa ISO
já traduzida). **Para voltar ao inglês**, use a ISO original.

## 🔒 Segurança

- Baixe o patch **só pela página de [Releases](../../releases) deste repositório**.
- Confira o arquivo com o `SHA256SUMS.txt` do zip (Windows: `certutil -hashfile RG_PTBR.xdelta SHA256`; Linux/macOS:
  `sha256sum -c SHA256SUMS.txt`).
- Faça backup do seu cartão de memória antes de jogar (no PCSX2, o `Mcd001.ps2` da pasta `memcards`).

## ❓ Não funcionou?

| Sintoma | Causa provável |
|---|---|
| O Delta Patcher dá erro de checksum ou "source file" | A ISO não é a europeia original 1:1 (ou já foi traduzida antes). Confira o CRC32/SHA-1 da tabela acima. |
| O jogo abriu em outro idioma | Reinicie e escolha **Português** na tela de idiomas. |
| Textos misturados (parte em inglês, parte em português) depois de atualizar | Você carregou um *save state* feito com a versão anterior. Reinicie o jogo e continue pelo save do cartão de memória. |
| Tela preta ou travamento | Abra uma issue informando onde aconteceu. |

## 🐞 Achou um erro?

Abra uma [issue](../../issues/new/choose) usando o formulário "Erro na tradução". Informe a versão, o capítulo, o lugar do
jogo e, se puder, mande um print. Toda correção de português também é bem-vinda.

## 🙏 Créditos

- **Tradução, revisão e ferramentas:** [DHverso](https://github.com/dhverso).
- **Acompanhe o DHverso:** [site](https://dhverso.com.br), [YouTube](https://www.youtube.com/@dhversobr) e [X](https://x.com/dhverso).
- **Fontes livres** usadas nas imagens: Asap, M PLUS Rounded 1c, Rubik, Saira, Source Sans 3, Ysabeau e Protest Revolution,
  entre outras.

**Como foi feita:** a tradução usou ferramentas de IA. Os textos foram revisados com o contexto da história, o texto japonês
e o jeito de falar de cada personagem, medidos para caber nas caixas e testados no jogo. Se achar uma frase estranha, abra uma
[issue](../../issues), porque toda sugestão ajuda.

## ⚖️ Aviso legal e uso

- Esta é uma **tradução feita por fãs, para fãs**, **gratuita** e **sem fins lucrativos**.
- **Não temos nenhuma ligação** com a Sony Interactive Entertainment, a Level-5 ou qualquer outra empresa envolvida no jogo.
  O projeto não é oficial, nem aprovado ou apoiado por elas.
- *Rogue Galaxy* e todos os nomes, marcas e personagens pertencem aos seus donos (© Sony Interactive Entertainment /
  Level-5).
- O patch contém **apenas as diferenças** em relação ao jogo original e **não funciona sem uma cópia do jogo**. O jogo não é
  distribuído aqui. Não peça nem compartilhe ISOs neste repositório.
- Pode usar e compartilhar o patch à vontade, **de graça**. Ele **não pode ser vendido** nem monetizado. Se alguém cobrou por
  ele, você foi enganado. Veja [LICENSE.txt](LICENSE.txt).
- Se você é detentor de algum direito e quer que algo seja retirado, abra uma issue ou entre em contato pelo GitHub.

Apoie a franquia comprando os jogos oficiais.
