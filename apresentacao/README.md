# Apresentação final — Sistema de Controle de Estoque

Deck de 14 slides (16:9) para ~15 minutos, focado no código: cada tela técnica
mostra o trecho real de `src/` à esquerda e as decisões de projeto à direita
(por que assim, quanto custa, onde é fraco). Base: `docs/relatorio-final.md`.

| # | Tela | Código | Quem | Tempo |
|---|---|---|---|---|
| 1 | Abertura | — | Patrick | ~30s |
| 2 | Problema e solução | menu real | Patrick | ~1min |
| 3 | Estrutura do código | diagrama dos 5 arquivos | Patrick | ~1min |
| 4 | Programa principal | `main.py` · `match`, `Path(__file__)` | Eduardo | ~1min |
| 5 | Estruturas de dados | `Produto`, dicionário, cópia rasa | Eduardo | ~1min15 |
| 6 | Persistência | `carregar` / `salvar` | Eduardo | ~1min15 |
| 7 | Cadastro | cláusulas de guarda | Eduardo | ~1min15 |
| 8 | Busca sequencial | pseudocódigo × Python, armadilha do −1 | Agnaldo | ~1min15 |
| 9 | Entrada e saída | invariante do saldo | Agnaldo | ~1min15 |
| 10 | Consultas | import local contra ciclo | Patrick | ~1min15 |
| 11 | Relatório e complexidade | tabela O(1)/O(n) | Patrick | ~1min15 |
| 12 | Testes | método + os 12 cenários (entrada → esperado) | Agnaldo | ~1min15 |
| 13 | Próximos passos | SQLite, pytest, ambientes dev/prod, CI | Eduardo | ~1min30 |
| 14 | Conclusão | conceito → onde está no código | Todos | ~45s |

A divisão de quem fala é uma sugestão; as notas de cada tela (com perguntas
prováveis) ficam no bloco `application/hyperframes-slideshow+json` do `index.html`.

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

- `index.html` — os 14 slides, estilos, notas e o passador do modo direto.
- `assets/fonts/` — EB Garamond, Inter e JetBrains Mono (com as licenças OFL).
- `vendor/` — GSAP e o runtime do HyperFrames, para funcionar offline.
