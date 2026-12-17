---
name: reconciliar-posicoes
description: Monta a lista de posições reais do dono (contas, fundos, imóveis, participações) e liga a cada uma as linhas da planilha, do IRPF, dos Pix e dos eventos, explicando as diferenças. Use depois de importar IRPF ou planilha, ou quando o dono perguntar "onde está meu dinheiro".
---

# Reconciliar posições

Uma **posição** é uma coisa do mundo real: "Banco Exemplo · conta corrente",
"Corretora Fictícia · Tesouro", "Apartamento". Fontes diferentes falam da mesma
posição com nomes diferentes; esta skill liga todas elas.

## Lista de posições

Uma entrada por posição, mantida com o dono:

```ts
{ id: "exemplo-cdb", name: "Banco Exemplo · CDB", group: "Bancos",
  sheet: ["exemplo-cdb"],            // contas da planilha (somadas na mesma data)
  irpf: ["Renda fixa · Banco Exemplo"], // rótulos do irpf.jsonl (somados por 31/12)
  pix: "Banco Exemplo",              // emissor nos comprovantes: prova que a conta está em uso
  event: "Startup Exemplo",          // eventos esperados (venda, resgate)
  link: "inferida: ...",             // quando a ligação é um palpite, diga qual
  why: "..." }                       // motivo conhecido da diferença planilha × IRPF
```

## Regras

- **Todo rótulo do IRPF pertence a exatamente uma posição.** Rótulos sem posição
  saem num relatório de "não mapeados"; não some nada escondido.
- Se uma ligação é inferência (nomes diferentes que parecem a mesma coisa), marque
  em `link` e pergunte ao dono.
- Planilha e IRPF medem coisas diferentes: planilha costuma ser valor de mercado
  numa data qualquer; IRPF é custo de aquisição em 31/12. Mostre a diferença
  (`gap`) e o motivo só se for conhecido; senão escreva "não sei".
- Uma posição que só aparece em Pix (conta usada, sem saldo) fica "sem valor", não
  zero.

## Saída

`data/investimentos/reconcile.json` com, por posição: fontes, último valor de cada
fonte, diferença planilha × IRPF, evidência de uso no ano, e o campo `today` (ver a
skill `foto-de-hoje`). Mais `checks.unmapped_irpf` e `checks.unmapped_pix`.

A lista de posições é do dono: guarde-a em `data/investimentos/posicoes.json`,
comece vazia e cresça com ele, uma posição confirmada de cada vez.
