# Agência Criativa Web — SASS + BEM

Projeto convertido para uma estrutura SASS modular, mantendo o layout e as classes BEM do módulo anterior.

## Estrutura

```text
agencia-criativa-web/
├── css/
│   └── estilos.css          # CSS final usado pelo HTML
├── scss/
│   ├── _variaveis.scss      # cores, fontes, espaçamentos e tokens
│   ├── _mixins.scss         # padrões reutilizáveis
│   ├── _base.scss           # reset e estilos globais
│   ├── _componentes.scss    # botões, cards e formulários
│   ├── _layout.scss         # seções, navegação e responsividade
│   └── estilos.scss         # ponto de entrada com @use
├── index.html
├── package.json
└── README.md
```

## Requisitos

- Node.js instalado.
- npm disponível no terminal.

## Instalação e compilação

Na raiz do projeto, execute:

```bash
npm install
npm run sass:build
```

O comando compila `scss/estilos.scss` para `css/estilos.css`. O arquivo CSS incluído no pacote é o stylesheet BEM da etapa anterior, preservado como fallback; a compilação do novo SASS deve ser executada após instalar as dependências. Para recompilar automaticamente enquanto edita os arquivos SASS:

```bash
npm run sass:watch
```

O `index.html` já referencia `css/estilos.css`.

## Recursos SASS utilizados

- **Partials:** os arquivos iniciados por `_` organizam responsabilidades.
- **`@use`:** o arquivo `scss/estilos.scss` carrega os módulos sem usar o antigo `@import`.
- **Variáveis:** cores, tipografia, largura do container, raios, sombras e escala de espaçamento ficam centralizados em `_variaveis.scss`.
- **Mixins:** `botao-padrao`, `espacamento-secao` e `foco-visivel` evitam repetição.
- **Operadores:** a escala de espaçamento usa `math.div()` e multiplicação para derivar medidas proporcionais.
- **Aninhamento:** aplicado com moderação em componentes BEM, usando `&__element` e `&--modifier`.

## Teste responsivo

Abra o `index.html` com Live Server e use o DevTools para conferir larguras próximas a 1440px, 992px, 768px e 375px. Verifique navegação, grids, cards, formulário e ausência de rolagem horizontal.

## Publicação manual no GitHub

Este projeto foi preparado localmente. Para atualizar seu repositório por conta própria, copie a pasta `scss/`, a pasta `css/`, o `index.html`, `package.json` e este README para a pasta do projeto no repositório e faça o commit/push pelo método que preferir.
