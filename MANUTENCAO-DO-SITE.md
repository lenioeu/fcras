# Manutenção do site do FCRAS-ES

O site é **um único arquivo**, o `index.html`, publicado pelo GitHub Pages. Não há banco de dados nem programa para instalar: qualquer alteração é feita editando esse arquivo e salvando no GitHub. Em 1 a 3 minutos o site no ar é atualizado.

## Como editar pelo próprio GitHub (sem instalar nada)

1. Abra https://github.com/lenioeu/fcras e clique em `index.html`.
2. Clique no ícone de lápis (*Edit this file*).
3. Use `Ctrl+F` para achar o trecho a mudar (veja abaixo o que procurar).
4. Faça a alteração e clique em **Commit changes**, descrevendo o que mudou.
5. Espere alguns minutos e recarregue o site. Se não mudar, recarregue sem cache (`Ctrl+Shift+R`).

> Antes de editar, é prudente baixar uma cópia do `index.html`. De todo modo, o GitHub guarda todas as versões: em *History* é possível ver e restaurar qualquer versão anterior.

## Incluir, retirar ou alterar um Conselho

Procure por `const CONSELHOS = [`. Cada Conselho é uma linha:

```js
{ sigla:"CRTR-13", nome:"Conselho Regional de Técnicos em Radiologia da 13ª Região", profissao:"Radiologia", site:"https://crtr13.com.br", logo:LOGOS["CRTR-13"] },
```

- **Ordem:** não importa; o site coloca os Conselhos em ordem alfabética pela sigla.
- **Logo:** pode ser `"logos/arquivo.png"` (enviando o arquivo para uma pasta `logos/` no repositório), o endereço da imagem na internet, ou uma logo embutida em `const LOGOS = {`. A logo embutida é a mais segura, porque não depende do site de terceiros. Use fundo branco ou transparente.
- **Logo branca** (feita para fundo escuro): acrescente `inverter:true` na linha.
- **Limite:** o desenho foi pensado para até **14 Conselhos**. A contagem por extenso ("Quatorze Conselhos…"), a grade de cartões, as logos em volta do mapa e o Plenário se ajustam sozinhos.

As logos originais em PNG ficam em [`recursos-do-site/logos-dos-conselhos/`](recursos-do-site/logos-dos-conselhos/). Use-as somente com autorização de cada Conselho e, se possível, substitua-as pelos arquivos oficiais em alta resolução.

## Mudar o número do contador ("Representamos +de 200.000")

Procure por `data-total="200000"` e troque o número (sem pontos). O texto do quadro fica logo ao lado (`Representamos`, `profissionais da saúde no Espírito Santo`).

## Atualizar a Carta de Princípios no site

A Carta aparece em uma janela de leitura (botão "Ler a Carta de Princípios na íntegra"). O texto fica no `index.html`, entre `<article class="cr-text"` e `</article>`: cada artigo é um `<p class="art">`, cada parágrafo um `<p class="par">` e cada inciso um `<li>`. Depois da aprovação, retire o selo "Minuta" (procure por `Minuta ·`) e atualize a data no fecho.

## Outros pontos que ainda dependem do Fórum

- **E-mail oficial:** procure por `contato@fcras-es.org.br (exemplo)` e troque pelo endereço definitivo.
- **Formulário de contato:** ainda não envia mensagens. O GitHub Pages não processa formulários; é preciso ligar um serviço gratuito (Formspree, Web3Forms) ou trocar por um link de e-mail.
- **Rodapé:** retire a menção "Protótipo para aprovação" quando o site for aprovado.
- **Domínio próprio (opcional):** registrar algo como `fcras-es.org.br` e ligar em *Settings → Pages → Custom domain*. Depois disso, atualize os endereços de `og:url`, `og:image` e `canonical` no início do `index.html` e a imagem de compartilhamento volta a funcionar no novo endereço.

## Decisões de projeto (para quem for mexer no visual)

- **Cores:** a interface usa a paleta do Governo do ES (SECOM): azuis `#5081A0 #366C88 #365A6D`, marsala `#B16C73 #9C5C6A #7B4A55`, cinzas `#CFCFCF #7B7B7A #585857`, na proporção 60% azul, 30% branco/cinza e 10% marsala. As **cores puras da bandeira** (`#0096E1`, branco, `#F09BBE`) aparecem só no mapa, nas faixas e na marca.
- **Fonte:** Open Sans (a mesma da marca).
- **Marca:** sempre a partir dos arquivos de [`marca/`](marca/), conforme o [`MARCA.md`](marca/MARCA.md). Não redesenhe.
- **Mapa do ES:** 78 municípios (malha IBGE simplificada). O mapa acompanha a página: aparece na abertura, se desfaz em "Quem somos", volta a se juntar nos Objetivos e recebe as logos na seção dos Conselhos. A estrutura é apresentada com um zoom que parte da logo do Fórum.
- **Celular:** as animações foram simplificadas para não travar (sem desfoque de fundo, mapa preso ao cartão na abertura). Quem usa "reduzir movimento" no aparelho vê o site sem animações.
- **Textos:** justificados, com hifenização automática em português.
- **Imagem de compartilhamento:** `og-image.png` (1200×630), gerada a partir de [`recursos-do-site/imagem-de-compartilhamento/og-image-gerador.html`](recursos-do-site/imagem-de-compartilhamento/og-image-gerador.html).
