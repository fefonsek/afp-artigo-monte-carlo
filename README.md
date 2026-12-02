# Apresentação: Maggauer e Fina (2025), risco econômico em comunidades de energia

Slides em Quarto (revealjs) para a disciplina **Avaliação Financeira de Projetos**, Prof. Cleiton Martins Duarte Silva, Mestrado Profissional em Administração, IFMG Campus Formiga.

**Artigo:** MAGGAUER, K.; FINA, B. Monte Carlo simulation-based economic risk assessment in energy communities. *Energy Reports*, v. 13, p. 987-1003, 2025.
DOI: <https://doi.org/10.1016/j.egyr.2024.12.046> (acesso aberto, licença CC BY-NC 4.0)

**Apresentação:** Felipe Luiz Fonseca, 11/11/2026.

**Slides on-line:** <https://fefonsek.github.io/afp-artigo-monte-carlo/>

## Como usar os slides

- Abra `docs/index.html` no navegador. O arquivo é autocontido: funciona sem internet.
- Tecla **S**: visão do apresentador, com notas de fala e cronômetro.
- Tecla **F**: tela cheia. **M**: menu. **Esc**: visão geral. **G**: ir para um slide.

## Roteiro e tempo (cerca de 15 min)

Versão expositiva: só o que o artigo traz, sem leitura própria.

| Slide | Tempo | Slide | Tempo |
|---|---|---|---|
| 1. O artigo | 0:30 | 10. As incertezas do modelo | 1:00 |
| 2. Contexto: comunidades de energia | 0:45 | 11. Monte Carlo em 7 passos | 0:45 |
| 3. O problema e a lacuna | 1:00 | 12. Resultado 1: contratação x investimento direto | 1:00 |
| 4. Objetivo do estudo | 0:45 | 13. Resultado 2: o limite da margem do contratado | 0:45 |
| 5. Referencial I: rentabilidade e financiamento | 0:45 | 14. Resultado 3: Monte Carlo x ingênuo x sensibilidade | 1:00 |
| 6. Referencial II: incerteza e Monte Carlo | 0:45 | 15. Conclusões das autoras | 1:15 |
| 7. Referencial III: como medir o risco | 1:00 | 16. Limitações apontadas pelas autoras | 1:00 |
| 8. Os casos e as duas formas de financiar | 1:00 | 17. Mensagem final | 0:30 |
| 9. O modelo de VPL | 1:00 | **Total** | **14:45** |

Os slides 18 e 19 são apêndice, só para perguntas. Tempos estimados pelo tamanho das notas de fala.

## Versões

- **Atual (branch `main`):** versão expositiva.
- **Com a leitura estatística:** tag `v1-olhar-estatistico` e branch `versao-olhar-estatistico` no GitHub. O HTML dessa versão também está em `arquivo/apresentacao-v1-olhar-estatistico.html` (fora de `docs/`, não aparece no site).

## Estrutura

| Pasta ou arquivo | Conteúdo |
|---|---|
| `index.qmd` | Slides e notas de fala |
| `ifmg.scss`, `fonts.css`, `fonts/` | Tema visual (paleta PPGA IFMG, fonte Inter, licença OFL) |
| `dados/` | Transcrição das Tabelas 3, 6, 7, 8 e 10 e das inclinações da Figura 9 |
| `scripts/graficos.py` | Gera os gráficos em `img/` a partir de `dados/` |
| `perguntas-provaveis.md` | 4 perguntas prováveis com sugestão de resposta |
| `arquivo/` | HTML da versão anterior, com a leitura estatística |
| `docs/` | Versão renderizada, publicada pelo GitHub Pages |

## Renderizar de novo

```bash
python scripts/graficos.py
quarto render
```

## Publicar no GitHub Pages

O repositório `fefonsek/afp-artigo-monte-carlo` já existe. No PowerShell, dentro desta pasta:

```powershell
cd D:\Projetos\mestrado\afp-artigo-monte-carlo
git init
git add .
git commit -m "Apresentação Maggauer e Fina (2025), Avaliação Financeira de Projetos"
git branch -M main
git remote add origin https://github.com/fefonsek/afp-artigo-monte-carlo.git
git push -u origin main
```

Depois, no GitHub: **Settings > Pages**, *Deploy from a branch*, branch **main**, pasta **/docs**, **Save**. Em um ou dois minutos o link fica ativo:
<https://fefonsek.github.io/afp-artigo-monte-carlo/>

Se o repositório foi criado com README ou licença, o push é recusado. Nesse caso, rode antes `git pull origin main --allow-unrelated-histories` e depois o `git push`.
