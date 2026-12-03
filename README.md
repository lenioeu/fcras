# FCRAS-ES — Fórum dos Conselhos Regionais da Área da Saúde do Espírito Santo

> **Profissões diferentes, um só território.**

Este repositório guarda o acervo do FCRAS-ES desde a sua criação: o site oficial, a identidade visual, a Carta de Princípios, os ofícios, as pautas e o histórico do Fórum. Ele existe para que as próximas Coordenações e os Conselhos que vierem a integrar o Fórum encontrem em um só lugar tudo o que já foi feito e possam continuar o trabalho.

- **Site no ar:** https://lenioeu.github.io/fcras/
- **Repositório:** https://github.com/lenioeu/fcras

## O que há aqui

| Pasta / arquivo | Conteúdo |
|---|---|
| `index.html` | O site inteiro em um único arquivo (texto, animações, logos dos Conselhos e Carta de Princípios). É o que o GitHub Pages publica. |
| `favicon.*`, `apple-touch-icon.png`, `og-image.png` | Ícones do site e imagem que aparece ao compartilhar o link (WhatsApp, redes sociais). |
| [`marca/`](marca/) | Identidade visual oficial: manual (`MARCA.md`), cores e tipografia (`fcras-es-tokens.css` / `.json`), símbolo e assinaturas em SVG e PNG. Resumo do manual mais abaixo. |
| [`documentos/modelos/`](documentos/modelos/) | Modelos de ofício, ofício circular, ofício conjunto e nota pública com a identidade visual (ver abaixo). |
| [`documentos/carta-de-principios/`](documentos/carta-de-principios/) | Minuta original da Carta de Princípios e a versão revisada (limpa e com marcações de alteração). |
| [`documentos/oficios/`](documentos/oficios/) | Ofício conjunto dos Conselhos à SESA e ofício circular aos Conselhos. |
| [`documentos/reunioes/`](documentos/reunioes/) | Pautas (e, quando houver, atas) das reuniões do Fórum, uma pasta por reunião. |
| [`recursos-do-site/`](recursos-do-site/) | Arquivos de apoio do site: logos dos Conselhos em PNG e o gerador da imagem de compartilhamento. |
| [`HISTORICO.md`](HISTORICO.md) | Linha do tempo do Fórum. |
| [`MANUTENCAO-DO-SITE.md`](MANUTENCAO-DO-SITE.md) | Como alterar o site sem conhecimento de programação: incluir um Conselho, mudar o contador, trocar textos, publicar. |

## Modelos de documentos

Modelos em Word (.docx) já com a identidade visual do Fórum: assinatura horizontal no cabeçalho, fonte Open Sans, cores da marca e a faixa da bandeira no rodapé. Os campos a preencher estão **entre colchetes e em marsala**; depois de preenchidos, deixe o texto na cor normal (azul-escuro).

| Modelo | Quando usar |
|---|---|
| [Ofício](documentos/modelos/Modelo_Oficio_FCRAS-ES.docx) | Comunicação do Fórum, assinada pela Coordenação, a um destinatário. |
| [Ofício circular](documentos/modelos/Modelo_Oficio_Circular_FCRAS-ES.docx) | Comunicação da Coordenação a todos os Conselhos integrantes. |
| [Ofício conjunto](documentos/modelos/Modelo_Oficio_Conjunto_FCRAS-ES.docx) | Documento assinado pelos Presidentes de vários Conselhos (ex.: ofício à SESA). |
| [Nota pública](documentos/modelos/Modelo_Nota_Publica_FCRAS-ES.docx) | Manifestação pública do Fórum (art. 9º da Carta de Princípios). |

<p>
<img src="documentos/modelos/_recursos/previews/Modelo_Oficio_FCRAS-ES.png" width="24%" alt="Modelo de ofício">
<img src="documentos/modelos/_recursos/previews/Modelo_Oficio_Circular_FCRAS-ES.png" width="24%" alt="Modelo de ofício circular">
<img src="documentos/modelos/_recursos/previews/Modelo_Oficio_Conjunto_FCRAS-ES.png" width="24%" alt="Modelo de ofício conjunto">
<img src="documentos/modelos/_recursos/previews/Modelo_Nota_Publica_FCRAS-ES.png" width="24%" alt="Modelo de nota pública">
</p>

Dicas:
- **Numeração:** um número sequencial por tipo de documento e por ano (Ofício nº 001/2027, Ofício Circular nº 001/2027…). Registre cada documento enviado em `documentos/` e no [HISTORICO.md](HISTORICO.md).
- **Fecho:** "Respeitosamente," para autoridades de hierarquia superior; "Atenciosamente," nos demais casos, conforme o Manual de Redação da Presidência da República.
- **Fonte:** se o computador não tiver a Open Sans, instale-a gratuitamente pelo [Google Fonts](https://fonts.google.com/specimen/Open+Sans); sem ela, o Word troca por outra fonte.
- **Imagens do cabeçalho e do rodapé:** ficam em `documentos/modelos/_recursos/`, caso seja preciso montar outro modelo.

## Manual de identidade visual

<p>
<img src="marca/previews/horizontal-colorido.png" width="49%" alt="Assinatura horizontal colorida">
<img src="marca/previews/horizontal-colorido-fundo-escuro.png" width="49%" alt="Assinatura horizontal em fundo escuro">
</p>
<p>
<img src="marca/previews/vertical-colorido.png" width="32%" alt="Assinatura vertical">
<img src="marca/previews/horizontal-mono-escuro.png" width="32%" alt="Monocromática escura">
<img src="marca/previews/horizontal-mono-branco.png" width="32%" alt="Monocromática branca">
</p>

A referência técnica oficial é o arquivo [`marca/MARCA.md`](marca/MARCA.md); o texto abaixo reproduz o manual (v1.0, dez/2026).

Fórum dos Conselhos Regionais da Área da Saúde do Espírito Santo.
Conceito: **"Profissões diferentes, um só território."**
Este arquivo é a referência técnica para pessoas, sistemas e IAs que vão aplicar a marca.

### 1. Símbolo
- O contorno real do Espírito Santo (malha do IBGE, simplificada) aparece no centro, metade norte em azul e metade sul em rosa, divididas por uma linha horizontal.
- Uma **cruz vazada** recortada do próprio estado é a faixa branca da bandeira em forma de sinal de saúde. Ela é cortada por uma **dobra diagonal** (do canto superior esquerdo ao inferior direito do centro) que separa duas metades levemente deslocadas.
- **Dois arcos** de círculo envolvem o estado como um abraço: o azul em cima e à esquerda, o rosa embaixo e à direita. As aberturas ficam no eixo nordeste–sudoeste do ES.
- A cruz é **sempre vazada** e **nunca vermelha**.
- Geometria em viewBox 0 0 100 100: arcos com r = 43, espessura 7 e pontas arredondadas; estado em escala 0,76 com o centro em (46, 50); cruz com braços de 16 × 6,5.
- Arquivos-fonte: `marca/svg/fcras-es-simbolo-*.svg`. **Não redesenhe; use sempre os arquivos.**

### 2. Assinaturas
| Versão | Uso | Proporções (H = altura do símbolo) |
|---|---|---|
| Horizontal (preferencial) | sites, ofícios, cabeçalhos | espaço 0,18H · sigla 0,40H em ExtraBold · nome 0,125H em Regular, 2 linhas |
| Vertical | capas, banners, peças quadradas | espaço 0,16H · sigla 0,30H · nome 0,10H, 3 linhas centralizadas |
| Símbolo isolado | favicon, avatar, selo | só quando o nome já aparece em outro lugar |

Quebras de linha do nome:
- Horizontal: "Fórum dos Conselhos Regionais da Área / da Saúde do Espírito Santo".
- Vertical: "Fórum dos Conselhos Regionais / da Área da Saúde / do Espírito Santo".

### 3. Área de proteção e tamanho mínimo
- X = espessura do arco (7% da altura do símbolo). Deixe livre um espaço de **2X** em volta de qualquer versão.
- Símbolo: no mínimo 16 px na tela ou 8 mm impresso.
- Horizontal: no mínimo 140 px ou 35 mm de largura.
- Vertical: no mínimo 90 px ou 22 mm de largura.

### 4. Cores
#### Símbolo (cores puras da bandeira do ES; só no símbolo)
| Nome | HEX | RGB | CMYK* |
|---|---|---|---|
| Azul bandeira | #0096E1 | 0 150 225 | 100 33 0 12 |
| Branco | #FFFFFF | 255 255 255 | 0 0 0 0 |
| Rosa bandeira | #F09BBE | 240 155 190 | 0 35 21 6 |

#### Interface (proporção: 60% azul · 30% branco e cinza · 10% marsala)
| Token | HEX | RGB | CMYK* |
|---|---|---|---|
| azul-500 | #5081A0 | 80 129 160 | 50 19 0 37 |
| azul-600 | #366C88 | 54 108 136 | 60 21 0 47 |
| azul-700 | #365A6D | 54 90 109 | 50 17 0 57 |
| azul-900 (texto e fundo escuro) | #1B323E | 27 50 62 | 56 19 0 76 |
| marsala-500 | #B16C73 | 177 108 115 | 0 39 35 31 |
| marsala-600 | #9C5C6A | 156 92 106 | 0 41 32 39 |
| marsala-700 | #7B4A55 | 123 74 85 | 0 40 31 52 |
| cinza-300 | #CFCFCF | 207 207 207 | 0 0 0 19 |
| cinza-500 | #7B7B7A | 123 123 122 | 0 0 1 52 |
| cinza-700 | #585857 | 88 88 87 | 0 0 1 65 |

\*CMYK convertido matematicamente. Valide com prova de cor na gráfica; o Pantone deve ser definido junto com ela.

Texto:
- Sobre fundo claro: principal #1B323E, secundário #366C88, suave #585857.
- Sobre fundo escuro: #FFFFFF e #CFCFCF.

### 5. Versões de cor
1. **Colorida**: sobre branco ou fundos muito claros. Sigla #1B323E, nome #366C88.
2. **Colorida em fundo escuro**: sobre #1B323E. Sigla #FFFFFF, nome #CFCFCF.
3. **Monocromática escura**: tudo em #1B323E (impressão em 1 cor, carimbo, documentos P&B).
4. **Monocromática branca (negativo)**: tudo em #FFFFFF, sobre fundos escuros ou fotos escuras.

### 6. Tipografia
- **Open Sans** (Google Fonts, licença livre). Alternativa quando ela não estiver disponível: Arial, Helvetica, sans-serif.
- Sigla: ExtraBold 800, espaçamento entre letras −0,01em.
- Nome por extenso: Regular 400.
- Títulos: Bold 700. Subtítulos: SemiBold 600. Texto corrido: Regular 400, entrelinha 1,5.
- Rótulos: Bold 700, caixa-alta, espaçamento entre letras +0,12em.

### 7. Usos incorretos (não fazer)
- Distorcer, inclinar ou girar a marca.
- Trocar as cores ou usar degradês.
- Preencher a cruz de vermelho ou de qualquer cor; ela é sempre vazada.
- Aplicar contorno, sombra ou brilho.
- Retirar os arcos ou o contorno do estado.
- Mudar a fonte ou reescrever o nome.
- Aplicar sobre fundos com pouco contraste.
- Usar junto com o brasão do Governo do ES, de forma que o Fórum pareça órgão oficial.
- Destacar o símbolo de uma única profissão junto à marca.

### 8. Arquivos
- `marca/svg/`: símbolo, horizontal e vertical nas 4 versões de cor, mais o favicon. Nos SVGs com texto, a fonte Open Sans é referenciada pelo nome; para impressão, converta o texto em curvas.
- `marca/png/`:
  - Símbolos em 512 e 1024 px.
  - Favicons em 16, 32 e 48 px.
  - Ícone de atalho do iPhone (`apple-touch-icon-180.png`).
  - Avatares de 1080 px: quadrado, redondo e escuro.
- `marca/fcras-es-tokens.json`: tokens para sistemas e IAs.
- `marca/fcras-es-tokens.css`: variáveis CSS prontas.

### 9. Instruções para IA e sistemas
Ao gerar peças com esta marca:
- Use os arquivos SVG/PNG oficiais e não recrie o símbolo.
- Use só as cores listadas aqui.
- Use Open Sans.
- Respeite a área de proteção e o tamanho mínimo.
- Mantenha o tom institucional, sério e acolhedor.
- O Fórum reúne Conselhos profissionais autônomos; não é órgão do governo.

## Conselhos integrantes (dez/2026)

COREN-ES · CRBio-10 · CRBM-7 · CREF22/ES · CREFITO-15 · CREFONO-6 · CRESS-ES · CRF-ES · CRM-ES · CRMV-ES · CRN-4 · CRO-ES · CRP-16 · CRTR-13

A lista oficial é a que estiver aprovada pelo Plenário. No site, ela fica no bloco `CONSELHOS` do `index.html` (ver [MANUTENCAO-DO-SITE.md](MANUTENCAO-DO-SITE.md)).

## Como organizar o acervo daqui em diante

- **Uma pasta por reunião** em `documentos/reunioes/`, no formato `AAAA-MM-DD-assunto` (ex.: `2027-02-10-2a-reuniao-ordinaria`), com pauta, ata e anexos.
- **Documentos aprovados** substituem a minuta, mas a minuta fica guardada (não apague versões antigas: o histórico também é memória institucional).
- **Registre no `HISTORICO.md`** cada fato relevante: instalação, eleições da Coordenação, adesão de novos Conselhos, notas públicas, ofícios enviados e respostas recebidas.
- **Nunca publique** dados pessoais desnecessários (CPF, endereço, telefone pessoal, assinaturas digitalizadas). O repositório é público.

## Responsáveis

- Organização inicial do Fórum, do site e do acervo: Procuradoria Jurídica do CREFITO-15 (Lenio Goularte), dez/2026.
- A cada nova Coordenação, atualize esta seção com os responsáveis pelo repositório e dê acesso de escrita a eles no GitHub (*Settings → Collaborators*).
