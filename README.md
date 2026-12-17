# Verzel Playwright

Automação **Playwright** dos 11 casos de teste de carrinho e checkout da Verzel Store.

## Pré-requisitos

- Node.js 18 ou superior
- npm
- Git

## Como clonar

```bash
git clone https://github.com/pablofrm/Verzel-Playwright.git
cd Verzel-Playwright
```

## Como instalar o Playwright

Instale as dependências do projeto e o navegador Chromium usado pela suíte:

```bash
npm install
npx playwright install chromium
```

## Como executar

Executar todos os testes:

```bash
npm test
```

Executar com navegador visível:

```bash
npm run test:headed
```

Abrir a interface do Playwright:

```bash
npm run test:ui
```

Abrir o relatório HTML da última execução:

```bash
npm run test:report
```

A suíte gera relatório HTML e prints do resultado de cada cenário.

## Lógica da automação

A automação está em `tests/verzel-store.spec.js` e cobre os 11 casos criados para a Verzel Store, agrupados por heurísticas de teste:

| Caso | O que valida |
| --- | --- |
| CT-STR-01 | Bloqueio da 6ª unidade pela interface |
| CT-STR-02 | Bloqueio da 6ª unidade pela API |
| CT-FUN-01 | Frete e desconto abaixo do limite |
| CT-FUN-02 | Frete grátis no limite exato de R$ 200,00 |
| CT-FUN-03 | Remoção do cupom antes de aplicar outro |
| CT-DAT-01 | Sanitização de espaços e caixa do cupom |
| CT-DAT-02 | Cupom inválido sem alterar valores |
| CT-DAT-03 | Valores monetários com duas casas decimais |
| CT-PLA-01 | Mensagens legíveis em viewport mobile |
| CT-OPE-01 | Revogação do frete grátis ao cair abaixo do limite |
| CT-TIM-01 | Cupom expirado sem alterar valores |

A lógica principal é:

1. Abrir a loja e adicionar produtos ao carrinho pela interface.
2. Aplicar cupons válidos, inválidos, expirados e com espaços/caixa diferentes.
3. Conferir subtotal, desconto, frete e total no resumo do pedido usando os atributos `data-valor` da página.
4. Validar mensagens dinâmicas, como limite de quantidade e valor faltante para frete grátis.
5. Usar a API de cálculo do carrinho quando o caso pede validação de backend.
6. Documentar bugs conhecidos com `test.fail`, sem esconder a falha: frete grátis em R$ 200,00 exatos e API aceitando 6 unidades.

## Estrutura

```text
Verzel-Playwright/
├── package.json
├── playwright.config.js
└── tests/
    └── verzel-store.spec.js
```

## Autor

Pablo Fernando Ramos Martins — Analista de QA.

## Resultado esperado

11 cenários executados, com relatório HTML e prints. Os bugs conhecidos aparecem como falha esperada (`test.fail`).

## Problemas comuns

Se o navegador não estiver instalado, rode `npx playwright install chromium`.
