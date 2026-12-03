# FCRAS-ES · Identidade visual v1.0 (dez/2026)

Fórum dos Conselhos Regionais da Área da Saúde do Espírito Santo.
Conceito: **"Profissões diferentes, um só território."**
Este arquivo é a referência técnica para pessoas, sistemas e IAs que vão aplicar a marca.

## 1. Símbolo
- O contorno real do Espírito Santo (malha do IBGE, simplificada) aparece no centro, metade norte em azul e metade sul em rosa, divididas por uma linha horizontal.
- Uma **cruz vazada** recortada do próprio estado é a faixa branca da bandeira em forma de sinal de saúde. Ela é cortada por uma **dobra diagonal** (do canto superior esquerdo ao inferior direito do centro) que separa duas metades levemente deslocadas.
- **Dois arcos** de círculo envolvem o estado como um abraço: o azul em cima e à esquerda, o rosa embaixo e à direita. As aberturas ficam no eixo nordeste–sudoeste do ES.
- A cruz é **sempre vazada** e **nunca vermelha**.
- Geometria em viewBox 0 0 100 100: arcos com r = 43, espessura 7 e pontas arredondadas; estado em escala 0,76 com o centro em (46, 50); cruz com braços de 16 × 6,5.
- Arquivos-fonte: `svg/fcras-es-simbolo-*.svg`. **Não redesenhe; use sempre os arquivos.**

## 2. Assinaturas
| Versão | Uso | Proporções (H = altura do símbolo) |
|---|---|---|
| Horizontal (preferencial) | sites, ofícios, cabeçalhos | espaço 0,18H · sigla 0,40H em ExtraBold · nome 0,125H em Regular, 2 linhas |
| Vertical | capas, banners, peças quadradas | espaço 0,16H · sigla 0,30H · nome 0,10H, 3 linhas centralizadas |
| Símbolo isolado | favicon, avatar, selo | só quando o nome já aparece em outro lugar |

Quebras de linha do nome:
- Horizontal: "Fórum dos Conselhos Regionais da Área / da Saúde do Espírito Santo".
- Vertical: "Fórum dos Conselhos Regionais / da Área da Saúde / do Espírito Santo".

## 3. Área de proteção e tamanho mínimo
- X = espessura do arco (7% da altura do símbolo). Deixe livre um espaço de **2X** em volta de qualquer versão.
- Símbolo: no mínimo 16 px na tela ou 8 mm impresso.
- Horizontal: no mínimo 140 px ou 35 mm de largura.
- Vertical: no mínimo 90 px ou 22 mm de largura.

## 4. Cores
### Símbolo (cores puras da bandeira do ES; só no símbolo)
| Nome | HEX | RGB | CMYK* |
|---|---|---|---|
| Azul bandeira | #0096E1 | 0 150 225 | 100 33 0 12 |
| Branco | #FFFFFF | 255 255 255 | 0 0 0 0 |
| Rosa bandeira | #F09BBE | 240 155 190 | 0 35 21 6 |

### Interface (proporção: 60% azul · 30% branco e cinza · 10% marsala)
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

## 5. Versões de cor
1. **Colorida**: sobre branco ou fundos muito claros. Sigla #1B323E, nome #366C88.
2. **Colorida em fundo escuro**: sobre #1B323E. Sigla #FFFFFF, nome #CFCFCF.
3. **Monocromática escura**: tudo em #1B323E (impressão em 1 cor, carimbo, documentos P&B).
4. **Monocromática branca (negativo)**: tudo em #FFFFFF, sobre fundos escuros ou fotos escuras.

## 6. Tipografia
- **Open Sans** (Google Fonts, licença livre). Alternativa quando ela não estiver disponível: Arial, Helvetica, sans-serif.
- Sigla: ExtraBold 800, espaçamento entre letras −0,01em.
- Nome por extenso: Regular 400.
- Títulos: Bold 700. Subtítulos: SemiBold 600. Texto corrido: Regular 400, entrelinha 1,5.
- Rótulos: Bold 700, caixa-alta, espaçamento entre letras +0,12em.

## 7. Usos incorretos (não fazer)
- Distorcer, inclinar ou girar a marca.
- Trocar as cores ou usar degradês.
- Preencher a cruz de vermelho ou de qualquer cor; ela é sempre vazada.
- Aplicar contorno, sombra ou brilho.
- Retirar os arcos ou o contorno do estado.
- Mudar a fonte ou reescrever o nome.
- Aplicar sobre fundos com pouco contraste.
- Usar junto com o brasão do Governo do ES, de forma que o Fórum pareça órgão oficial.
- Destacar o símbolo de uma única profissão junto à marca.

## 8. Arquivos
- `svg/`: símbolo, horizontal e vertical nas 4 versões de cor, mais o favicon. Nos SVGs com texto, a fonte Open Sans é referenciada pelo nome; para impressão, converta o texto em curvas.
- `png/`:
  - Símbolos em 512 e 1024 px.
  - Favicons em 16, 32 e 48 px.
  - Ícone de atalho do iPhone (`apple-touch-icon-180.png`).
  - Avatares de 1080 px: quadrado, redondo e escuro.
- `fcras-es-tokens.json`: tokens para sistemas e IAs.
- `fcras-es-tokens.css`: variáveis CSS prontas.

## 9. Instruções para IA e sistemas
Ao gerar peças com esta marca:
- Use os arquivos SVG/PNG oficiais e não recrie o símbolo.
- Use só as cores listadas aqui.
- Use Open Sans.
- Respeite a área de proteção e o tamanho mínimo.
- Mantenha o tom institucional, sério e acolhedor.
- O Fórum reúne Conselhos profissionais autônomos; não é órgão do governo.
