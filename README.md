# Verzel Playwright

Automação Playwright dos 11 casos de teste de carrinho e checkout da Verzel Store.

```bash
npm install
npx playwright install chromium
npm test
npm run test:report
```

Relatório HTML e prints de cada cenário. Bugs conhecidos documentados com `test.fail`: frete grátis em R$ 200,00 exatos e API aceitando 6 unidades.
