# Afiação de ferramentas · Montador de orçamento · ARA 3289

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Monta um orçamento honesto de afiação de ferramentas a partir de materiais, tempo de bancada e margem.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Monta um orçamento honesto de afiação de ferramentas a partir de materiais, tempo de bancada e margem. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Orçamento que esconde a mão de obra ensina que seu tempo é grátis.
- Margem não é ganância: paga desgaste, aluguel e semanas fracas.
- Receba a entrada antes de comprar material de peça sob encomenda.
- Escreva o que o orçamento não inclui; surpresa é o que o cliente lembra.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:32890> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Custo do material** = `96.0`
- **Horas de bancada** = `0.83`
- **Valor da hora** = `35.0`
- **Margem (%)** = `30.0`

Saídas:

- **Total do orçamento**: `162.56`
- **Mão de obra**: `29.05`
- **Subtotal antes da margem**: `125.05`
- **Entrada de 50%**: `81.28`

```console
$ ./bin/ara3289 demo
Tool Sharpening Quote Builder
{"agent": "ara3289", "name": "Tool Sharpening Quote Builder", "inputs": [96.0, 0.83, 35.0, 30.0], "result": [162.56, 29.05, 125.05, 81.28]}
$ ./bin/ara3289 calculate 96.0 0.83 35.0 30.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3289","port":32890}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio de planejamento, não substitui a experiência de bancada: rendimentos, perdas e preços são suas entradas, e material real varia. Confira números críticos numa peça de teste antes de comprometer estoque caro. A moeda é sem unidade — use a sua.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
