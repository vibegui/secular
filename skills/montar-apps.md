---
name: montar-apps
description: Gera os quatro apps do Secular (Patrimônio, Alocação, Pix do mês, Movimentações) como HTML autocontido a partir dos dados do dono, confere que nada sensível vazou e os coloca na sala do deco.chat. Use depois de qualquer importação ou quando o dono pedir para ver os números.
---

# Montar os apps

Cada app é um único HTML (CSS, JS e SVG embutidos) com **só os dados que ele mostra**.
Funciona sozinho no navegador e embutido na sala do deco.chat (handshake MCP Apps:
tema claro/escuro e altura automática).

| App | Mostra |
|---|---|
| `patrimonio` | foto de hoje, série da planilha, bens do IRPF, entradas esperadas |
| `alocacao` | última foto por instituição e por moeda |
| `pix` | Pix enviados por mês e categoria |
| `movimentacoes` | tabela filtrável de Pix por mês e categoria |

## Gerar

1. Junte num único JSON, no formato de `examples/dados-exemplo.json` (dados
   fictícios), só os campos que os apps mostram: `foto` (a foto de hoje),
   `accounts` e `snapshots` (planilha), `irpf` (totais por 31/12 e categorias),
   `eventos`, `fx` e `pix`. Valores em centavos inteiros.
2. Os textos próprios do dono (nome da planilha, notas, o que ainda não entra)
   vão em `meta`.
3. Para cada app, escreva um HTML que embute esse JSON (ou só a parte que o app
   usa) e desenha as tabelas e gráficos em SVG, sem biblioteca externa e sem
   buscar nada na rede.
4. Teste primeiro com `examples/dados-exemplo.json`; só depois use os dados do dono.

## Antes de mostrar

- Não gere um app que tenha algo parecido com CPF, CNPJ, conta mascarada,
  sequência longa de dígitos, telefone, e-mail ou caminho de comprovante. Se
  aparecer, pare e diga onde.
- Se algo for sair da sala (um exemplo, um print), procure nele os valores e nomes
  reais do dono (lidos de `data/`) e só libere com zero ocorrências. Ao relatar,
  mostre só arquivo, linha e tipo, nunca o valor.

## Colocar na sala

Envie cada HTML como app/anexo da sala do deco.chat. Os apps de dados reais ficam
**só** na sala privada do dono; nunca publique os HTML gerados com dados reais.
