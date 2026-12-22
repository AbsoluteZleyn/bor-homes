# BOR | Modular home builder

[Live demo / Открыть демо](https://velar-trio-lab.vshu2025.chatgpt.site/bor/)

![BOR](media/00.webp)

The base price alone is not enough to compare home designs.

**Try it**  Select a design, add a terrace, switch on the lights and inspect the quote.

**Scope**  Delivery and utilities excluded. 

**Built with**  React · TypeScript · Three.js · React

## Run locally

Node.js 24 and Python 3.11+. The demo uses Russian UI and fictional data.

```sh
npm ci
npm run build
npm test
python -m http.server 8080 --directory dist
```

Open http://localhost:8080. Publish the contents of dist on a static host. Keep private credentials outside the web build.

## Смета модульного дома

Цена проекта зависит от фундамента, террасы и отделки.

Выберите проект и добавьте террасу. Включите свет в 3D-модели и проверьте смету в форме показа.

Доставка и подключение сетей рассчитываются отдельно. Данные демонстрационные. Для локального запуска выполните команды выше.
