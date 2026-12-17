---
name: foto-de-hoje
description: Dá o patrimônio de hoje posição por posição, com o valor mais novo de cada uma, sua data, tipo e fonte, separando saldos informados, estimativas e valores antigos. Use quando o dono perguntar "quanto eu tenho" ou informar um saldo novo.
---

# Foto de hoje

## Quando o dono informa um saldo

Cada saldo que o dono diz na sala vira uma linha em
`data/investimentos/saldos-reportados.jsonl`:

```json
{"date":"2026-12-01","position_id":"exemplo-cdb","value_cents":6100000,"currency":"BRL","fx":null,"kind":"statement","source":"mensagem do dono na sala, 01/12/2026"}
```

- `kind`: `statement` (saldo de extrato ou app do banco) ou `estimate` (avaliação do
  próprio dono, como imóvel ou carro). Estimativas são somadas à parte.
- Várias linhas da mesma posição na mesma data são componentes e se somam
  (conta + caixinhas). Use `part` para dizer qual componente é.
- Valor em dólar precisa de `fx` e `fx_source` (por exemplo PTAX do dia) para entrar
  no total em reais; sem câmbio, fica fora do total e aparece como pendente.
- Saldo 0 informado encerra a posição.
- `source` aponta a mensagem de onde veio. Nunca registre um saldo que o dono não
  disse ou que não está num documento.

## Como escolher o valor de hoje

Para cada posição, a fonte mais nova vence:

1. **recente**: saldo informado (reportado ou estimativa);
2. **irpf**: custo em 31/12 do último IRPF que a declara;
3. **planilha**: última foto da planilha;
4. **encerrada**: saldo 0 informado, ou sumiu do IRPF/planilha;
5. **sem-valor**: nenhuma fonte. Aparece como faltando, nunca como R$ 0.

## Como mostrar

- Total geral com o aviso "soma valores de datas e tipos diferentes".
- Três blocos: Recente, Estimativa, Antigo, cada um com total, datas e número de
  posições.
- Lista de posições sem valor e de encerradas hoje.
- Termine perguntando o saldo das posições mais velhas ou sem valor, uma por vez.

Guarde o resultado no campo `today` de `data/investimentos/reconcile.json` (ver
`reconciliar-posicoes`); o app Patrimônio (`montar-apps`) mostra essa foto.
