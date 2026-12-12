# Last Train Home

Jogo 2D para navegador em que o trem é a base entre as partidas. O projeto combina progressão persistente, líderes felinos com maestria e eventos por horário. Dá para jogar com teclado ou por gestos de deslizar no celular.

**Tecnologias:** Phaser, TypeScript, Vite, Vitest e Playwright.

[Build de demonstração](https://gameweb-xi.vercel.app) · [Documentação do projeto](docs/README.md)

## Como rodar

Use Node.js 22.13+ dentro da série 22 ou uma versão LTS mais recente e compatível.

```bash
npm ci
npm run dev
```

## Validação local

```bash
npm run lint
npm test
npm run build
```

Para os testes rápidos de navegação, instale o Chromium do Playwright (`npx playwright install chromium`) e deixe `npm run preview -- --port 4173` rodando em outro terminal após o build:

```bash
npm run test:smoke -- --url=http://127.0.0.1:4173
npm run test:smoke:mobile -- --url=http://127.0.0.1:4173
```

## Por onde começar no código

- [Inicialização da aplicação](src/app/bootstrap/startApp.ts): HUD, controles e integração com o Phaser.
- [Simulação e progressão](src/game/simulation/core/createGameStore.ts): estado do jogo e regras de progressão.
- Cenas: [prólogo](src/phaser/scenes/PrologueScene.ts), [trem](src/phaser/scenes/TrainHubScene.ts) e [estação](src/phaser/scenes/StationRunScene.ts).
- [Script dos testes rápidos](scripts/playtest-smoke.mjs).

Para acompanhar o desenvolvimento: [estado atual](docs/00-current-status.md), [critérios de qualidade](docs/09-qa-and-definition-of-done.md) e [operação](docs/11-hardening-and-ops.md).
