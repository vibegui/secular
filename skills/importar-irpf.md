---
name: importar-irpf
description: Importa a seção "Bens e Direitos" das declarações de IRPF como fotos de 31/12, a custo de aquisição, conferindo cada total com a própria declaração. Use quando o dono enviar uma declaração (PDF ou texto) ou pedir o histórico de bens declarados.
---

# Importar declaração de IRPF

## Entrada

- PDFs das declarações em `data/irpf/` (pasta privada, fora do git).
- Converta cada PDF em texto com `pdftotext -layout <arquivo>.pdf <arquivo>.txt`.
  Se o PDF tiver senha, **o dono digita a senha** num terminal ou diálogo do sistema
  (por exemplo `qpdf --decrypt --password-file=-`); a senha nunca passa pelo chat.
  Se não der para abrir, registre a declaração como faltando e siga com as outras.

## O que extrair

Só a tabela "DECLARAÇÃO DE BENS E DIREITOS". Cada declaração traz duas datas: 31/12
do ano anterior e 31/12 do ano-base. Para cada item, uma linha em
`data/investimentos/irpf.jsonl`:

```json
{"date":"2025-12-31","year_source":"IRPF-2026-2025-declaracao","group":"07","code":"01","category":"Fundos","label":"Fundo · Banco Exemplo DI","value_cents":12345600}
```

- `label` é curto: o tipo (pelo grupo/código da Receita) mais o nome da instituição
  ou do ativo. **Nunca copie** CPF, CNPJ, número de conta, agência, endereço, placa,
  RENAVAM ou matrícula.
- Valores em centavos inteiros. São custo de aquisição, não valor de mercado: diga
  isso sempre que mostrar.

## Conferência (obrigatória)

- A soma dos itens de cada data tem de bater com a linha "Bens e direitos em
  31/12/AAAA" da declaração. Se não bater, a importação falha e você mostra a
  diferença; não "ajeita" nenhum valor.
- Se duas declarações dão a mesma data (ano anterior de uma, ano-base da outra),
  vale a mais recente: ela pode ser retificadora.

## Saída para o dono

Uma linha por ano: total em 31/12 e de qual declaração veio. Depois, as categorias
do ano mais novo. Avise quais anos faltam e por quê (sem PDF, senha, layout).

Para montar o `label`, mantenha com o dono uma lista curta de nomes de instituições
e ativos que ele usa: é a única coisa que sai da "Discriminação" do bem. O resto da
descrição fica no PDF.
