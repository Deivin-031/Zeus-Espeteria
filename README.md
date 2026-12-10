# Zeus Espeteria — versão 1.2.4
Hospede os arquivos na raiz de um repositório GitHub Pages. Sem configuração Firebase, funciona em modo local de demonstração. Os dados locais não são migrados automaticamente para a nuvem. Para produção: crie projeto Firebase, habilite Authentication e Email/Password, crie usuário, crie Firestore, publique firestore.rules e preencha config.js com a configuração Web. A mesma conta pode acessar os mesmos dados em vários aparelhos online. Não há suporte a vendas offline na nuvem. O armazenamento em um único documento é provisório e limitado a 1 MiB; migrar para coleções antes de uso prolongado. Não há perfis de funcionários ainda. Backup JSON exportável, sem restauração automática. Testar antes de usar com vendas reais.


Acesso persistente: conecte cada aparelho uma vez com a mesma conta Firebase. A sessão é mantida no navegador até desconectar em Ajustes ou perder a sessão. Não há senha embutida no código. Aparelhos compartilhados devem ser desconectados quando necessário.


## Versão 1.3.0
- Edição do nome da comanda aberta.
- Transferência de comandas abertas ou pendentes para uma única comanda, sem nova baixa de estoque e preservando a origem dos itens.
- Comandas podem ser deixadas para pagamento posterior e consultadas em uma nova aba.
- Comandas pendentes podem receber novos itens em dias posteriores.
- Registro do pagamento na data em que for recebido, mantendo a data original de cada item vendido.
- Relatórios distinguem vendas, pagamentos recebidos e saldo de comandas a pagar.
- Encerramento do expediente bloqueado enquanto houver comandas abertas não transferidas para pagamento posterior.
- Nenhuma limpeza ou migração destrutiva dos dados existentes.


## Versão 1.3.1
- Estoque com ações separadas para entrada, saída, perda e correção da quantidade física.
- Correções registradas como ajuste de estoque, sem gerar gasto nem ser contabilizadas como perda.
- Histórico de movimentações identifica entradas, saídas, perdas e correções.
- Movimentações antigas sem classificação podem ser reclassificadas sem alterar o saldo atual.


## Versão 1.3.2
- Na entrada de estoque, a quantidade informada gera uma estimativa do valor da reposição com base no custo unitário cadastrado.
- O valor realmente pago continua opcional e pode ser informado/alterado manualmente.
- Se registrar somente a quantidade, o custo unitário existente é preservado e nenhum gasto de reposição é lançado.
- Se informar o valor pago, é possível registrar em Gastos e, separadamente, atualizar o custo unitário para as próximas vendas.
