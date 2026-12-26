---
name: conferir-com-o-banco
description: Conferir se o app "Onde foi o dinheiro" (Grão) bate com o banco do Arthur (C6) e limpar lançamentos repetidos. Use quando ele disser que o site não bate com a conta, que a fatura do site está diferente da do banco, que tem gasto duplicado, ou pedir uma limpeza geral dos dados.
---

# Conferir o app com o banco

O Arthur compara o Grão com o app do C6 e às vezes os números não batem. Quase sempre o motivo é um destes:

1. **O mesmo gasto lançado duas vezes.** Prints da fatura aberta entram por três caminhos, cada um com um formato de id:
   - planilha de prints montada pelo chat: `print-c6-<cartão>-<data>-…`;
   - planilha de prints mais antiga: `print-<data>-…-u` (ou `-1de2` para parcelas);
   - botão "+ print" do app: `p…` ou `q…` seguido de um hash.
   O mesmo gasto vindo de dois caminhos tem a mesma data, o mesmo valor (às vezes 1 centavo de diferença) e a mesma parcela. O app junta esses casos sozinho em `reconcileProvisional`. Dois iguais do **mesmo** caminho podem ser compras de verdade (duas corridas de Uber do mesmo preço): não apague sem perguntar.
2. **Apple Pay com o valor cheio de uma compra parcelada.** O atalho grava o total; a fatura traz a parcela 1/N. Se parcela × N ≈ total (até 2 centavos por parcela), o provisório do Apple Pay sai.
3. **Compra perto do fechamento que o banco pôs na fatura seguinte.** O banco usa a data em que processou, não a da compra. O app guarda em `t.fatura` (mês do vencimento, `AAAA-MM`) a fatura que o print do banco mostrou; sem isso, vale a data da compra.
4. **Parcelas futuras.** A fatura do banco já mostra as próximas parcelas (2/3, 3/3). O app prevê essas parcelas em `parcelasFuturas` a partir da última conhecida.
5. **Fatura paga.** O Arthur marca no cartão da fatura ("marcar como paga") e digita quanto o banco cobrou. Fica em `PAGAS['AAAA-MM do vencimento'] = {valor, at}`, que sincroniza. O cartão mostra a diferença para o que o site soma.
6. **Mês que ainda não aconteceu.** Aluguel, condomínio e salário só aparecem quando caem. O Início mostra, no mês corrente, "Ainda vem este mês", com a renda mínima do objetivo (`obj:renda`) e as contas fixas (`FIXED`) que ainda não caíram.

## Como conferir

Peça o print do banco (tela "Fatura do cartão", com o valor e as primeiras compras). Leia os dados com a ferramenta do Supabase (`execute_sql`), sempre só para ler primeiro. O estado fica numa linha da tabela `dados`, na coluna `estado` (JSON): `tx` são os lançamentos, `deleted` os ids apagados, `over` as categorias trocadas à mão.

Refaça a conta do site para a fatura que o banco mostra (cartão fecha dia `estado->'cartao'->>'fecha'`, vence dia `->>'vence'`):

```sql
with t as (
  select x->>'id' id, x->>'date' d, (x->>'amount')::numeric a, x->>'source' src,
         coalesce((x->>'prov')::bool,false) prov, x->>'parcela' p, x->>'month' m, x->>'fatura' fat, x->>'raw' raw
  from dados, jsonb_array_elements(estado->'tx') x
  where x->>'method'='Crédito' and coalesce(x->>'card','') !~* 'FLASH|BENEF'
    and not (estado->'deleted') ? (x->>'id')
)
select * from t where d between '<dia seguinte ao fechamento anterior>' and '<fechamento>' order by d;
```

Lembre: parcela 2/N em diante entra pela competência (`month` + 1 mês = mês do vencimento), e `fatura`, quando existe, manda.

Procure repetidos em todos os lançamentos:

```sql
with t as (
  select x->>'id' id, x->>'date' d, (x->>'amount')::numeric a, x->>'method' me, coalesce((x->>'prov')::bool,false) prov,
         case when x->>'id' ~ '^print-c6-' then 'c' when x->>'id' ~ '^print-' then 's' else left(x->>'id',1) end fam, x->>'raw' raw
  from dados, jsonb_array_elements(estado->'tx') x where not (estado->'deleted') ? (x->>'id')
)
select d, a, me, string_agg(fam||' '||raw||' ['||id||']', ' | ') from t
group by d, a, me having count(*)>1 and (count(distinct fam)>1 or bool_or(prov)) order by d desc;
```

Monte para o Arthur uma tabela curta: o que está errado e quanto soma. Mostre que, tirando isso, o site chega no valor do banco.

## Como limpar

**Pergunte antes de mudar os dados.** Apagar no Supabase não tem desfazer pelo app.

- Para apagar, ponha o id em `deleted` **e** tire de `tx`. Só tirar de `tx` não basta: outro aparelho mandaria de volta.
- Antes, veja se o id tem categoria em `over` e passe para o que fica.
- Entre dois repetidos, fique com o que já tem categoria.
- Para mover uma compra de fatura, grave `fatura` no lançamento.
- No fim, atualize a coluna `atualizado` para `now()`, para os aparelhos baixarem a versão nova.
- Mude os dados só depois que o código que entende os campos novos estiver no ar. Uma versão antiga do app subiria o estado sem eles.

```sql
update dados set
  estado = jsonb_set(jsonb_set(estado, '{deleted}', (estado->'deleted') || '["<id1>","<id2>"]'::jsonb),
           '{tx}', (select jsonb_agg(x) from jsonb_array_elements(estado->'tx') x where x->>'id' not in ('<id1>','<id2>'))),
  atualizado = now();
```

## Cuidados

- O repositório é público: nunca ponha valores, compras ou ids dos dados do Arthur em código, commit, pull request ou nesta skill.
- Não mande os dados para nenhum serviço de fora.
- Depois de limpar, rode de novo a conta da fatura e mostre o resultado ao Arthur.
