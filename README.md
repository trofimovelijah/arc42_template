# arc42_template

Шаблон сайта на MkDocs Material для документации по [arc42](https://arc42.org/): 12 разделов (требования — подраздел 1.3), ADR и раздел исследований.

## Локальная сборка

```bash
pip install -r requirements-docs.txt
mkdocs serve
```

Без переменной `MERMAID_BUILD_RENDER` диаграммы mermaid рендерятся в браузере. Для сборочного рендера в SVG нужны Node.js 22 и `@mermaid-js/mermaid-cli@12.2.0`.

## CI/CD

`pipeline.yml` запускает стадии test → build → deploy. Deploy срабатывает при push в `main` и по тегам `v*`; публикация идёт через mike в ветку `gh-pages`. В настройках Pages один раз выберите источник «Deploy from a branch → gh-pages».

## Лицензия

Тексты шаблона arc42 — CC BY-SA 4.0, см. [О шаблоне и лицензии](docs/about.md). Остальное — по файлу `LICENSE`.
