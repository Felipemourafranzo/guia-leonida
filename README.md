# Guia Leonida

Guia não oficial de **Grand Theft Auto VI**. O site reúne as seis regiões do estado de Leonida, os
personagens, os veículos, dicas para iniciantes, as novidades do jogo e um checklist para acompanhar o
progresso. Toda informação tem fonte, e todas as imagens são do kit de mídia oficial da Rockstar.

Projeto final da disciplina **Desenvolvimento de Interfaces (2/2026)**, com foco em acessibilidade
(WCAG 2.2 nível AA), contraste de cores e usabilidade.

- **Site publicado:** <https://felipemourafranzo.github.io/guia-leonida/>
- **Vídeo mostrando o site:** <https://youtu.be/uwB8nB2MYwo>
- **Repositório:** <https://github.com/Felipemourafranzo/guia-leonida>

---

## Sumário

1. [Sobre o projeto](#1-sobre-o-projeto)
2. [Páginas e funcionalidades](#2-páginas-e-funcionalidades)
3. [Guia de uso](#3-guia-de-uso)
4. [Acessibilidade](#4-acessibilidade)
5. [Tecnologias](#5-tecnologias)
6. [Estrutura de pastas](#6-estrutura-de-pastas)
7. [Como rodar o projeto](#7-como-rodar-o-projeto)
8. [Como o código funciona](#8-como-o-código-funciona)
9. [Paleta de cores](#9-paleta-de-cores)
10. [Passo a passo da construção](#10-passo-a-passo-da-construção)
11. [Limitações](#11-limitações)
12. [Créditos e aviso legal](#12-créditos-e-aviso-legal)

---

## 1. Sobre o projeto

GTA VI foi lançado em 19/11/2026 para PlayStation 5 e Xbox Series X|S. O Guia Leonida ajuda quem está
começando a conhecer o mundo do jogo: onde fica cada região, quem são os personagens, quais veículos já
têm nome oficial e o que fazer nas primeiras horas.

Três ideias guiaram o projeto:

- **Informação com fonte.** Cada item mostra de onde veio. O que a Rockstar ainda não divulgou (como a
  versão para PC e o modo online) aparece com a data da última checagem, sem boato.
- **Visual de trailer.** A página inicial muda de cena conforme a pessoa rola a página, como no site
  oficial do jogo, mas com identidade própria.
- **Acessível para todo mundo.** O site funciona pelo teclado, com leitor de tela, em celular e com as
  animações desligadas.

## 2. Páginas e funcionalidades

| Página | O que tem |
|---|---|
| **Início** (`index.html`) | Abertura com o logo de GTA VI, cenas de vídeo da Lucia e do Jason que avançam com a rolagem, tour pelas 6 regiões, galeria em carrossel, destaques do catálogo, linha do tempo de novidades e resumo do progresso |
| **Guia** (`guia.html`) | Catálogo com 35 itens (veículos, personagens, regiões e dicas), busca em tempo real, abas por categoria, filtro de favoritos e janela de detalhes com a fonte de cada informação |
| **Mapa** (`mapa.html`) | Pôster oficial de Leonida com zoom, marcadores das 6 regiões, cartão-postal oficial de cada uma e uma tabela com o resumo |
| **Checklist** (`checklist.html`) | 18 tarefas em 4 grupos, com barra de progresso e a lista de favoritos |
| **Contato** (`contato.html`) | Formulário com validação que explica cada erro (o envio é simulado) |
| **Entrar** (`login.html`) | Login e cadastro, usados para salvar favoritos e o checklist de cada pessoa (simulados) |
| **Acessibilidade** (`acessibilidade.html`) | O que foi feito para o site ser acessível e como relatar um problema |

Em todas as páginas há o menu de navegação, o botão de tema (claro/escuro), o botão **Acessibilidade**
e o rodapé com links, canais oficiais e créditos.

## 3. Guia de uso

### Navegar
- O menu do topo leva às 7 páginas, e a página atual fica marcada. No celular, o menu abre pelo botão
  de três linhas.
- Na primeira tecla **Tab** de qualquer página aparece o link **"Pular para o conteúdo"**, que leva
  direto ao conteúdo principal sem passar pelo menu.

### Página inicial
- Role a página para ver as cenas: o logo aparece, a frase acende, os vídeos da Lucia e do Jason avançam
  e as regiões trocam uma a uma.
- Na galeria, use as setas, as bolinhas ou o botão **Pausar**. As fotos trocam sozinhas a cada 6 segundos.
- A busca rápida leva direto para o resultado no Guia.

### Buscar no Guia
- Digite no campo de busca. Os resultados aparecem enquanto você digita, sem diferenciar acentos nem
  maiúsculas ("pantano" encontra "Pântano").
- Use as abas para ver só uma categoria. Cada aba mostra quantos itens tem.
- **Ver detalhes** abre a descrição completa e a fonte. O coração adiciona aos favoritos (precisa estar
  conectado).
- A busca fica no endereço da página (por exemplo `guia.html?q=barco&cat=veiculos`), então dá para
  mandar o link de um resultado para outra pessoa.

### Explorar o mapa
- Aproxime com a roda do mouse, com a pinça no celular ou com os botões **+** e **−**. Arraste para mover.
- Clique numa região da lista ou num marcador para ver o cartão-postal oficial.
- Quem não puder usar o mapa tem as mesmas informações na tabela "Leonida em resumo".

### Conta, favoritos e checklist
- Em **Entrar**, crie uma conta com nome, e-mail e senha.
- Conectado, você pode favoritar itens do Guia e marcar as tarefas do Checklist. A barra mostra a
  porcentagem concluída, e tudo fica salvo na sua conta neste navegador.

### Atalhos de teclado

| Onde | Tecla | O que faz |
|---|---|---|
| Qualquer página | **Tab** / **Shift + Tab** | Avança / volta entre links e botões |
| Carrossel | **←** **→** | Foto anterior / próxima |
| Carrossel | **Home** / **End** | Primeira / última foto |
| Abas do Guia | **←** **→** | Troca de aba |
| Mapa | **←** **→** **↑** **↓** | Move o mapa |
| Mapa | **+** / **−** | Aproxima / afasta |
| Mapa | **0** | Centraliza o mapa |
| Janelas e painéis | **Esc** | Fecha |

## 4. Acessibilidade

A meta é a **WCAG 2.2 nível AA**.

### Painel de acessibilidade
O botão **Acessibilidade**, no topo de todas as páginas, abre um painel com:

- **Tema:** sistema, claro ou escuro;
- **Tamanho do texto:** de 87,5% a 150%;
- **Alto contraste:** preto, branco e amarelo;
- **Reduzir animações:** as cenas viram imagens paradas e a rolagem suave desliga;
- **Fonte para dislexia:** Atkinson Hyperlegible, com letras mais fáceis de distinguir;
- **Mais espaçamento** entre linhas e letras;
- **Sublinhar links;**
- **Restaurar padrões.**

As escolhas ficam salvas no navegador e valem para todas as páginas.

### O que foi aplicado no site
- **Contraste:** todas as combinações de texto e fundo passam de 4,5:1 nos três temas, calculadas pela
  fórmula da WCAG.
- **Teclado:** o site inteiro funciona sem mouse, com contorno de foco visível de 3 px.
- **Leitor de tela:** idioma `pt-BR`, títulos em ordem, regiões marcadas (`header`, `nav`, `main`,
  `footer`), texto alternativo em todas as imagens e avisos falados para buscas e erros de formulário.
- **Nada só por cor:** erros têm ícone e texto, a aba ativa fica preenchida e o favorito troca o coração
  vazio pelo cheio.
- **Movimento opcional:** o carrossel tem botão de pausar, e as animações desligam com "Reduzir
  animações" ou com a preferência do sistema (`prefers-reduced-motion`).
- **Telas pequenas e zoom:** o layout funciona de 320 px até o computador, sem rolagem lateral, e com o
  texto em 150%.
- **Alvos de toque** de pelo menos 44 px.
- **Verificação:** o axe-core não encontrou nenhuma violação nas 7 páginas, nos temas claro e escuro.

## 5. Tecnologias

| Tecnologia | Para que serve no projeto |
|---|---|
| **HTML5** | Estrutura das 7 páginas, com marcação semântica |
| **CSS3** | Visual do site; as cores de cada tema ficam em variáveis CSS |
| **JavaScript** (sem framework) | Busca, carrossel, formulário, login, tema, painel de acessibilidade, mapa e animações |
| **Bootstrap 5.3.3** | Grid, menu, janelas (modal), painel lateral (offcanvas), abas do login e avisos (toasts) |
| **Bootstrap Icons 1.11.3** | Ícones |
| **GSAP 3.15.0 + ScrollTrigger** | Animações ligadas à rolagem da página |
| **Lenis 1.3.27** | Rolagem suave |
| **Google Fonts** | Big Shoulders Display (títulos), Inter (texto) e Atkinson Hyperlegible (dislexia) |
| **GitHub Pages** | Publicação do site |

As bibliotecas vêm por CDN com a versão fixa e verificação de integridade (SRI). O projeto não tem
etapa de build nem precisa de `npm install`: basta abrir o `index.html`.

## 6. Estrutura de pastas

```
guia-leonida/
├── index.html              Início
├── guia.html               Catálogo com busca e abas
├── mapa.html               Mapa e regiões de Leonida
├── checklist.html          Checklist de progresso e favoritos
├── contato.html            Formulário de contato
├── login.html              Login e cadastro
├── acessibilidade.html     Declaração de acessibilidade
├── css/
│   ├── themes.css          Cores dos temas escuro, claro e alto contraste
│   ├── style.css           Estilo geral: cabeçalho, cards, botões, formulários, rodapé
│   └── cenas.css           Cenas animadas da página inicial (e a versão parada)
├── js/
│   ├── theme.js            Troca e salva o tema claro/escuro
│   ├── main.js             Funções comuns a todas as páginas
│   ├── a11y.js             Painel de acessibilidade
│   ├── data.js             Conteúdo do site (catálogo, novidades, checklist) com as fontes
│   ├── search.js           Cards, busca, abas, favoritos e janela de detalhes
│   ├── carousel.js         Carrossel
│   ├── form.js             Validação dos formulários
│   ├── auth.js             Login simulado, favoritos e checklist por usuário
│   ├── checklist.js        Checklist e barra de progresso
│   ├── mapa.js             Zoom e navegação do mapa
│   └── cenas.js            Animações da rolagem e cabeçalho
└── assets/
    ├── img/favicon.svg     Ícone da aba do navegador
    ├── img/jogo/           Imagens oficiais (WebP)
    └── cenas/              Quadros dos vídeos da Lucia e do Jason
```

## 7. Como rodar o projeto

O site é estático, então não precisa instalar nada.

**Opção 1: abrir direto.** Baixe ou clone o repositório e dê dois cliques no `index.html`.

**Opção 2 (recomendada): servidor local.** No VS Code, clique com o botão direito no `index.html` e
escolha *Open with Live Server*. Ou, no terminal, dentro da pasta do projeto:

```bash
python -m http.server 8000
```

Depois abra <http://localhost:8000> no navegador.

**Publicar no GitHub Pages:** no repositório, abra *Settings → Pages*, escolha *Deploy from a branch*,
o branch `main` e a pasta `/ (root)`. Em um ou dois minutos o site fica no ar.

## 8. Como o código funciona

- **Temas.** As cores ficam em variáveis no `css/themes.css` (por exemplo `--cor-fundo` e
  `--cor-texto`). O `js/theme.js` troca o atributo `data-bs-theme` do `<html>` entre `dark` e `light`, e
  cada tema dá outros valores às mesmas variáveis. A escolha fica salva no `localStorage`.
- **Conteúdo.** Tudo que aparece no Guia, nas novidades e no checklist está no `js/data.js`, com o campo
  `fonte` em cada item. O `js/search.js` lê esses dados e monta os cards na tela.
- **Busca.** A cada letra digitada, o `search.js` filtra a lista, ignora acentos e maiúsculas, atualiza
  os contadores das abas e o endereço da página.
- **Carrossel.** O `js/carousel.js` mostra uma foto de cada vez e troca a cada 6 segundos com um
  temporizador. Ele pausa quando a pessoa clica em Pausar, passa o mouse, usa o teclado nele ou pede para
  reduzir as animações.
- **Formulários.** O `js/form.js` confere cada campo ao enviar, mostra um resumo dos erros no topo e a
  mensagem embaixo de cada campo, e avisa o leitor de tela.
- **Login.** O `js/auth.js` guarda as contas no `localStorage` do navegador. Favoritos e checklist ficam
  separados por usuário.
- **Animações.** O `js/cenas.js` usa o GSAP com o ScrollTrigger para ligar cada cena à rolagem. Os vídeos
  da Lucia e do Jason são sequências de imagens desenhadas num `<canvas>`: rolar a página troca a
  imagem, como num livro de animação. Se a pessoa pedir menos movimento, nada disso é ligado e o CSS
  mostra a versão parada.

## 9. Paleta de cores

A paleta se inspira no pôr do sol de Vice City:

| Cor | Código | Uso |
|---|---|---|
| Roxo-noite | `#120B22` | Fundo do tema escuro |
| Rosa | `#FF4FA3` | Botões, links e títulos |
| Laranja | `#FF8A3D` | Degradê do pôr do sol |
| Creme | `#FFE8A3` | Detalhes, item ativo do menu e foco |
| Ciano | `#5EE7FF` | Detalhes pequenos |

No tema claro as cores de texto ficam mais escuras para manter o contraste. O rosa, por exemplo, vira
`#B3135F` sobre o fundo de areia `#FBF4EA`. O tema de alto contraste usa preto, branco e amarelo.

## 10. Passo a passo da construção

Cada etapa virou um ou mais commits, que podem ser vistos no histórico do repositório.

1. **Planejamento.** Leitura do enunciado, lista dos requisitos e pesquisa sobre o lançamento de GTA VI.
   Escolha do nome, das 7 páginas e da paleta.
2. **Estrutura e cores.** Criação das pastas e do repositório. Paleta em variáveis CSS para os três
   temas, com o contraste de cada combinação calculado pela fórmula da WCAG e ajustado até passar no AA.
   Troca de tema salva no navegador.
3. **Layout base.** Cabeçalho com "Pular para o conteúdo", menu responsivo, botão de tema e de
   acessibilidade, rodapé completo e o conteúdo em `js/data.js`.
4. **Carrossel.** Galeria com pausar, setas, indicadores e teclado.
5. **Catálogo.** Busca em tempo real, abas por categoria e janela de detalhes com a fonte.
6. **Contato, login e checklist.** Formulário com validação acessível, login e cadastro simulados,
   favoritos e checklist salvos por usuário.
7. **Acessibilidade.** Painel em todas as páginas e a página com a declaração de acessibilidade.
8. **Testes e correções.** Verificação com o axe-core, navegação pelo teclado, telas de 320 px a desktop
   e texto em 150%. Correções de contraste e de layout.
9. **Redesign "trailer".** Depois do lançamento, as imagens provisórias foram trocadas pelas do kit
   oficial. A página inicial ganhou as cenas ligadas à rolagem, e o mapa passou a usar o pôster oficial
   com zoom.
10. **Ajustes finais.** Tema claro completo, cena do Jason, correções de bugs na abertura e no tour,
    revisão dos textos e uma nova verificação com o axe-core sem nenhuma violação.

## 11. Limitações

- **O login é simulado.** O site não tem servidor: as contas ficam no `localStorage` do navegador, a
  senha é guardada só como hash e os dados não passam para outro navegador ou computador. Um login de
  verdade precisaria de um back-end.
- **O envio do formulário de contato também é simulado.** A mensagem não é enviada para lugar nenhum, e o
  site avisa isso.
- As informações do jogo foram checadas em 25/11/2026 e podem mudar com novos anúncios da Rockstar.

## 12. Créditos e aviso legal

- Desenvolvimento: **Felipe Moura Franzo**, disciplina Desenvolvimento de Interfaces (2/2026).
- Assistência de IA: Claude (Anthropic), usado como assistente na pesquisa, no código e nos textos,
  como descrito na Parte D do relatório.
- [Bootstrap](https://getbootstrap.com/) e [Bootstrap Icons](https://icons.getbootstrap.com/) (MIT),
  [GSAP](https://gsap.com/) e [Lenis](https://lenis.darkroom.engineering/) (MIT).
- Fontes [Big Shoulders Display](https://fonts.google.com/specimen/Big+Shoulders+Display),
  [Inter](https://fonts.google.com/specimen/Inter) e
  [Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible) (SIL Open Font License).
- Imagens, pôster do mapa, logo de GTA VI e quadros de vídeo: © Rockstar Games, do
  [kit de mídia oficial](https://www.rockstargames.com/VI/media), em uso não comercial e acadêmico.

> **Aviso legal:** o Guia Leonida é um site não oficial e sem fins lucrativos, sem afiliação com a
> Rockstar Games ou a Take-Two Interactive. Grand Theft Auto, GTA e Rockstar Games são marcas dos seus
> respectivos donos.
