# Super Mario Galaxy — Landing Page

Página de apresentação para um projeto temático inspirado em Super Mario Galaxy e uma versão cinematográfica fictícia.

## Visão geral

Este projeto é uma landing page estática com foco em experiência visual e interações suaves. O site combina:

- um hero com vídeos animados e composição espacial;
- navegação flutuante de seção;
- letreiro em movimento estilo marquee;
- seção de personagens com imagens e partículas;
- carrossel de trailers com navegação por botões e pontos;
- seção de estreia com ambientação cósmica;
- fundo animado de starfield gerado em `canvas`.

## Tecnologias usadas

- HTML5 sem framework
- CSS moderno com variáveis customizadas (`custom properties`)
- JavaScript vanilla
- `canvas` para animação de fundo estrelado
- vídeos em `webm` e `mp4`
- `iframe` para trailers do YouTube
- animações de scroll via script reutilizável

## Estrutura do projeto

- `index.html` — layout principal da página
- `css/styles.css` — estilos globais, tokens de design e responsividade
- `js/script.js` — lógica do `starfield`, leitura de tokens e animação
- `js/scroll-animations.js` — efeito parallax de scroll para elementos com `data-scroll-parallax`
- `assets/images/` — imagens dos personagens, estrelas e elementos decorativos
- `assets/videos/` — vídeos do hero com transparência e looping
- `docs/` — especificações das seções do site

## Recursos e destaques

- navegação interna por seções: `Hero`, `Personagens`, `Trailers`, `Estreia`
- hero cinematográfico com badge e chamada para ação
- carrossel de trailers acessível com roles ARIA e navegação por pontos
- efeitos visuais de parallax e partículas
- suporte a redução de movimento via `prefers-reduced-motion`
- design escuro com paleta cósmica e acentos em amarelo, roxo e turquesa

## Como abrir

Basta abrir `index.html` em um navegador moderno.

Para o melhor resultado, use um servidor local simples, por exemplo:

```bash
# Com Python 3
python -m http.server 8000
```

Em seguida, acesse:

```text
http://localhost:8000
```

## Observações

- O site é estático e não exige backend.
- A navegação suave e os efeitos de scroll são feitos em JavaScript puro.
- A paleta de cores e tokens de design estão definidos em `css/styles.css`.
- O projeto já contém documentação de seções em `docs/` para referência de layout e comportamento.

## Possíveis melhorias

- adicionar controle de tema claro/escuro
- ativar lazy loading para todos os vídeos
- implementar legendas ou descrições de acessibilidade adicionais
- adicionar testes visuais ou auditoria de desempenho
