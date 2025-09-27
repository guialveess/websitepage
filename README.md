# IC - Projeto da 1a Avaliacao

## 1. Objetivo

Criar um site estatico institucional (apenas HTML e CSS) para uma marca ficticia a escolha do trio (ex.: cafeteria, estudio de design, ONG, clinica, entre outros), focado em HTML semantico, CSS organizado e acessibilidade basica.

## 2. Regras e escopo

**Tecnologias**: apenas HTML5 + CSS3 (sem frameworks; permitido Google Fonts e icones via CDN).

**Estrutura dos arquivos (no minimo 3 arquivos .html)**

```bash
/projeto/
  index.html
  sobre.html (sugestao)
  contato.html
  /assets/
    /img/  (otimizar tamanhos)
    /css/
      styles.css
 README.md

```

- **Sem JavaScript** (menus e efeitos devem ser possiveis com CSS).
- **Sem construtores prontos** (Wix/WordPress etc.).

## 3. Paginas obrigatorias

1. **Home (index.html)**
- Hero* com Titulo, subtitulo e botao/ancora.
- Barra de navegacao com links para todas as paginas.
- Destaques em **cards** (min. 3) em **flex**.

*Hero: Essa secao na pagina inicial costuma apresentar uma imagem ou video impactante, um titulo conciso, um texto persuasivo e uma chamada para acao (CTA) que guia o visitante para as proximas etapas desejadas no site. 

1. **Sobre/Servicos/Produtos (sobre.html)**
- Secoes com titulos hierarquicos (`<h1>…<h3>`).
- Lista (ordenada ou nao) e uma **tabela simples** (ex.: planos, precos, agenda).

1. **Contato (contato.html)**
- Endereco ficticio + mapa .

## 4. Requisitos HTML minimos

**Semantica**: usar `header`, `nav`, `main` e `footer`.
**Acessibilidade basica**:

- Texto alternativo em imagens (`alt`).
- Ordem logica de titulos (sem pular do `h1` para `h4`).

**Links internos** funcionando e **breadcrumb** simples em paginas internas (opcional).

## 5. Requisitos CSS minimos

**Tipografia**: declarar 1-2 fontes via Google Fonts 

**Cores**: paleta com 4 cores principais (definir em `:root` com variaveis CSS).

**Layout**: usar **Flexbox** 

**Boas praticas**: evitar `!important`, evitar inline-style, usar classes.

## 6. Conteudo

Criar uma **identidade minima** (nome, slogan, paleta, icones).

Todos os textos devem ser **autenticos** (nada de *Lorem ipsum* puro na entrega final).

## 7. Entregaveis pelo Google Classroom

- **Link** do repositorio do Github com toda a estrutura solicitada.
- **Link** para um video de 1 minuto no maximo mostrando a navegacao do site e apontando 3 decisoes de design/codigo tomadas pela equipe.
- **Link** do site ativo (Github Pages, Vercel ou qualquer outra ferramenta)

Obs: No repositorio o arquivo **README.md** (obrigatorio) deve conter:

- Titulo do projeto + 1 paragrafo de descricao.
- Autores (trio) e papeis (quem cuidou de que).
- Paleta de cores (hexadecimal) + fontes usadas.
- Como abrir o projeto (basta abrir `index.html`).
- Checklist (copiar a secao do item 8 preenchida).

## 8. Checklist (colar no README e marcar)

- [ ]  3 paginas minimas (Home/Sobre/Contato) + links funcionando.
- [ ]  `header`, `nav`, `main`, `footer` usados com proposito.
- [ ]  Hero na pagina principal
- [ ]  **Tabela** simples presente.
- [ ]  Paleta no `:root` (variaveis CSS).
- [ ]  Google Fonts.
- [ ]  Imagens otimizadas com `alt` descritivo.
- [ ]  README com papeis, paleta, fontes e decisoes.
- [ ]  Site no ar.
- [ ]  Video de demonstracao.

## 9. Desafio bonus (1,0 ponto extra)

Design responsivo com uso de media queries (sem frameworks).

## 10. Sugestoes de papeis

- **Dev 1 – Estrutura e Acessibilidade** (HTML, semantica).
- **Dev 2 – Layout e Componentes** (Flex, cards, botoes).
- **Dev 3 – Estilo e Documentacao** (Paleta, tipografia, README, otimizacao de imagens).

Todos revisam o codigo uns dos outros (garantir consistencia).