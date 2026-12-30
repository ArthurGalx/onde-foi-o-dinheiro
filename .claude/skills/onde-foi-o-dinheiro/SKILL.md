---
name: onde-foi-o-dinheiro
description: Ajudar o Arthur com o app "Onde foi o dinheiro" (arthurgalx.github.io/onde-foi-o-dinheiro). Use quando ele mandar prints da fatura do C6 para lançar, pedir para mudar o app (visual, categorias, regras, telas), perguntar sobre os gastos dele ou quando algo do site, do Supabase ou do atalho do iPhone não funcionar.
---

# Onde foi o dinheiro

App de gastos pessoais do Arthur, que agora se chama **Grão** (o subtítulo continua "onde foi o dinheiro"). É uma página só (`index.html`), publicada pelo GitHub Pages a partir da branch `main` do repositório `ArthurGalx/onde-foi-o-dinheiro`. Os dados ficam no navegador e são sincronizados com o Supabase depois do login (e-mail e senha, ou link por e-mail no primeiro acesso e quando esquecer a senha). O Arthur divide a mesma conta com o Muse, que vê os mesmos gastos. Não ficam no repositório.

Fale com ele em português, com frases curtas e sem jargão.

## O que existe no app

- **Abas:** Início, Lançamentos, Orçamento e Mais. O Início mostra o total do mês, a rosca com a lista de categorias (tocar abre o mês a mês), a fatura, o gráfico mês a mês e até 3 avisos. Lançamentos é uma lista por dia; tocar num lançamento abre a escolha de categoria e o botão de apagar. Investimentos, lugares onde mais gastou, média, assinaturas, contas fixas, dados e a importação de arquivos ficam na aba Mais. O Arthur pediu o app enxuto: antes de pôr um bloco novo na tela, veja se ele cabe na aba Mais ou numa janela.
- **Arquivos aceitos:** fatura do C6 (`.xls`, com senha), extrato do C6 (`.xlsx`, com senha), extrato do Flash (`.csv`), CSV montado a partir de prints da fatura aberta e backup (`.json`).
- **Provisórios:** gastos que ainda não vieram em arquivo oficial. Podem vir do atalho do Apple Pay, do botão "+ lançamento" ou dos prints da fatura. Quando a fatura ou o extrato oficial é importado, cada provisório com o mesmo valor, até 4 dias de diferença e a mesma parcela sai, e o oficial fica no lugar. Provisório com mais de 45 dias sem par vira aviso.
- **Fatura do cartão:** cada lançamento vai para a fatura do mês em que vence (`dueYmOf`): `t.fatura` quando o print do banco disse, senão, para parcela 2/N em diante, o `month` gravado (fatura oficial importada grava o mês da fatura; prints e CSV gravam o mês anterior, então soma 1), senão a data da compra. Nos gastos do mês (`mOf`), todo lançamento do cartão de crédito (não Flash) conta no mês em que a fatura dele fecha (`fechaYmOf`): compras de 24/12 a 23/01 são de janeiro, porque o salário de janeiro paga essa fatura. Pix, débito e contas contam pela data. A fatura também mostra as parcelas futuras previstas (`parcelasFuturas`) e pode ser marcada como paga com o valor que o banco cobrou (`PAGAS`, que sincroniza). Quando o site não bater com o banco, use a skill `conferir-com-o-banco`.
- **Orçamento:** separa fixos (padrão em `FIXED_CATS`: Casa, Assinaturas, Tarifas e seguros, Impostos) e dia a dia. A troca que o Arthur fizer numa categoria fica em `BUDGET.limits['tipo:<categoria>']` ('fixo' ou 'var'), para sincronizar junto com o orçamento. Por isso, ao percorrer `BUDGET.limits`, pule essas chaves com `isLimitKey`. O gráfico do Orçamento mostra só o dia a dia. Os limites são padrão: valem todo mês até o Arthur mudar, e são editados numa janela só (`openLimites`). A mediana dos meses anteriores aparece ali apenas como referência ("média") e só é usada quando a categoria nunca teve limite salvo. O objetivo de investir fica no mesmo mapa, nas chaves `obj:valor`, `obj:ate`, `obj:base` e `obj:baseEm`, e `isLimitKey` pula toda chave com ":". Com objetivo, a conta é: limite do dia a dia = entrada esperada − fixos − o que guardar no mês. Os valores do objetivo são do Arthur e ficam só no app: nunca coloque nenhum deles no código, porque o repositório é público.
- **Categorias:** listas `RULES` (gastos), `INCOME_RULES` (entradas) e `BRANDS` (junta o mesmo lugar escrito de jeitos diferentes, como `APPLE.COM/BILL` e `APPLECOMBILL`), todas no `index.html`. As cores de cada categoria ficam em `CAT_META`.
- **Visual:** segue o design system "Marca pessoal - Arthur Galdino" (artifact `https://claude.ai/artifact/5BMRAmeRnij2cWJ72XKTxS`). Leia o `project/README.md` dele antes de mexer em cor ou fonte. As cores ficam nas variáveis CSS do começo do `index.html`. Texto sempre em `marinho` ou `chumbo`. O `azul-claro` é para blocos e nunca para texto. No máximo uma cor quente por peça. Sem degradê nem sombra forte. Por cima disso vem um tema em pixel, parente do app Rumo dele: cantos em degrau feitos com `box-shadow` (variáveis `--px` e `--pxk`), nenhum canto arredondado, fonte Pixelify Sans nos títulos, abas e botões, e ícones do Pixelarticons gratuito (`ICONS`). Os números continuam em IBM Plex Mono, para ler fácil. O layout é uma coluna só (no máximo 760px), com poucas caixas dentro de caixas e quase nenhum texto de ajuda: as regras finais ficam no bloco "Grão enxuto" do CSS. Nas janelas, a barra do título (`.dhead`) fica presa no alto, para o X estar sempre à vista no celular.
- **Supabase:** os arquivos `supabase*.sql` montam as tabelas e a função `registrar_gasto`, usada pelo atalho do iPhone. A GitHub Action `.github/workflows` faz uma consulta a cada 3 dias para o projeto gratuito não pausar.

## Lançar por print, no próprio app

O botão **"+ print"**, ao lado de "+ lançamento", lê prints com OCR (Tesseract.js, baixado do jsDelivr só no primeiro uso) dentro do navegador: a imagem não sai do aparelho. A pessoa escolhe se o print é da **Fatura do cartão** ou de **Pix ou débito**, escolhe um ou vários prints e confere tudo numa lista editável antes de salvar. O que aparece em dois prints (tela rolada) conta uma vez só, e o que já está no app (mesma data e valor) vem desmarcado. Fatura vira provisório `source:'print'`, que casa com a fatura; conta vira `source:'printconta'`, que casa com o extrato. O código fica na seção "lançar por print" do `index.html` (`printRows`, `printParse`, `printMerge`, `savePrints`).

Para testar sem internet: `npm i tesseract.js@5.1.1 @tesseract.js-data/por@1.0.0` numa pasta temporária e, no Playwright, sirva `tesseract.min.js`, `worker.min.js`, os arquivos do `tesseract.js-core` e o `por.traineddata.gz` com `context.route`.

## Lançar prints da fatura aberta pelo chat

Se ele preferir mandar os prints aqui no chat. Quando ele mandar prints da tela "Fatura do cartão" do app do C6:

1. **Leia todas as linhas.** Anote data, descrição exatamente como está escrita, valor e parcela ("Parcela 1 de 3" vira `1/3`).
2. **Ano:** o print mostra só dia e mês. Use o ano da compra: em uma fatura de janeiro, compras de novembro e dezembro são do ano anterior.
3. **Mês da fatura:** é o mês escrito no topo da tela ("Janeiro 27" = `01/2027`).
4. **Confira o total.** Some os valores e compare com o "Valor" no rodapé. Se faltar dinheiro, diga quanto falta e peça o print que faltou: normalmente é o topo da lista, com as compras mais novas, ou parcelas antigas.
5. **Monte o CSV** com `;` e esta primeira linha exata:

   ```
   Data;Descrição;Valor;Parcela;Fatura
   07/12/2026;DL *UBERRIDES;27,49;;01/2027
   06/12/2026;LATAM AIR*UNHDDL;153,92;1/3;01/2027
   ```

   Valor com vírgula e sem "R$". Parcela vazia quando a compra é à vista.
6. **Mande o arquivo pelo chat** (SendUserFile), nunca pelo repositório: o repositório é público. O nome segue o padrão `fatura-aberta-AAAA-MM-DD.csv`, e o `.gitignore` já ignora `*.csv`.
7. **Diga como importar:** salvar o arquivo no iPhone (Arquivos), abrir o site, ir em Mais, tocar em "Escolher arquivos" e escolher o CSV. Esse arquivo não precisa de senha. Importar o mesmo arquivo de novo não duplica nada. Se um print novo trouxer mais compras, pode mandar um CSV com tudo de novo.
8. **Categorias:** se várias linhas forem cair em "A classificar" e der para saber o lugar (Uber, restaurante, farmácia), proponha uma regra nova em `RULES` ou `BRANDS`. Nomes de pessoas (vendedor de maquininha) ficam para ele classificar no app.

Antes de mandar, teste o CSV no app (veja "Testar" abaixo): ele deve mostrar "N lançamentos novos importados" e todos como `prov: true`.

## Mudar o app

1. Trabalhe numa branch nova a partir da `main`, nunca direto na `main`: a `main` é o site no ar. Em toda mudança do app, troque `APP_VERSAO` no `index.html` (por exemplo, `2026-12-23b`). É ela que faz o iPhone perceber a versão nova e recarregar sozinho. Sem a troca, o app da Tela de Início pode ficar na versão antiga.
2. Edite o `index.html`. Mantenha o estilo do código: comentários curtos em português explicando o porquê.
3. **Testar:** o navegador da nuvem não alcança cdnjs. Baixe o SheetJS com `npm i xlsx@0.18.5` numa pasta temporária e, no Playwright, troque a URL `xlsx.full` pelo arquivo local com `page.route`. Abra a página com "Ver com dados de exemplo" (`#demoBtn`) ou importe um arquivo com `page.setInputFiles('#file', ...)`. Leia `TX` com `page.evaluate`. Confira que não houve `pageerror` e tire prints no celular (390×844) e no computador, nos modos claro e escuro.
4. Faça o commit, o push e abra o pull request. Diga a ele que o site só muda depois do merge, e que no iPhone pode ser preciso fechar e abrir o app de novo.

## Perguntas sobre os gastos

Os dados reais estão no Supabase, protegidos pelo login dele, e você não tem acesso. Para analisar, peça um destes:

- os prints da fatura;
- a planilha exportada em Mais › "Exportar planilha (.xlsx)";
- o backup em Mais › "Backup (.json)".

Responda com números simples: total, maiores categorias, o que é gasto pontual e o que se repete, e a previsão de fechamento. Diga quando a conta é estimativa.

## Cuidados

- Nunca coloque gastos, CSVs, backups ou dados pessoais dele no repositório: ele é público e o GitHub Pages publica tudo.
- A chave pública do Supabase no `index.html` pode ficar lá, porque o RLS protege os dados. Nenhuma outra chave ou senha entra no código.
- O código do atalho do iPhone (token) é secreto: não peça que ele cole no chat.
