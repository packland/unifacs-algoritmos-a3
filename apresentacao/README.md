# Apresentação final — Sistema de Controle de Estoque

Deck de 12 slides (16:9) para uma apresentação de ~15 minutos do trabalho
inteiro: o problema, a solução, os módulos, os testes e os próximos passos. O
conteúdo vem de `docs/relatorio-final.md` e do código em `src/`.

| # | Tela | Quem apresenta | Tempo |
|---|---|---|---|
| 1 | Abertura | Eduardo | ~45s |
| 2 | O problema | Eduardo | ~1min |
| 3 | A solução (menu) | Eduardo | ~1min |
| 4 | Módulos | Eduardo | ~1min |
| 5 | Como as peças se encaixam (POO) | Eduardo | ~1min |
| 6 | Módulos 1 e 5 · Cadastro e persistência | Eduardo | ~1min30 |
| 7 | Módulo 2 · Movimentações | Agnaldo | ~1min30 |
| 8 | Validações e erros | Agnaldo | ~1min |
| 9 | Módulos 3 e 4 · Consultas e relatório | Patrick | ~1min30 |
| 10 | Testes | Patrick | ~1min30 |
| 11 | Limitações e próximos passos | Patrick | ~1min30 |
| 12 | Conclusão e perguntas | Todos | ~1min |

A divisão de quem fala é uma sugestão; as notas de cada tela ficam no bloco
`application/hyperframes-slideshow+json` dentro do `index.html`.

## Dois jeitos de abrir

**1. Direto no navegador (o normal).** Dê dois cliques em `index.html`. A tela
se ajusta à janela e aparece o passador no rodapé:

- `→`, `Espaço`, `Enter`, `PageDown` ou clique em qualquer lugar: próxima tela
- `←`, `PageUp`, `Backspace`: tela anterior
- `Home` / `End`: primeira / última
- `index.html#7` abre direto na tela 7 (bom para ensaiar uma parte)

**2. Com o apresentador do HyperFrames** (notas do apresentador e aba de
audiência separada; precisa de Node.js):

```bash
npm run apresentar
```

Aperte `P` para abrir a tela da audiência — é essa aba que você compartilha no
Meet/Zoom.

## Arquivos

- `index.html` — os 12 slides, estilos, notas e o passador do modo direto.
- `assets/fonts/` — EB Garamond, Inter e JetBrains Mono (com as licenças OFL).
- `vendor/` — GSAP e o runtime do HyperFrames, para funcionar offline.
