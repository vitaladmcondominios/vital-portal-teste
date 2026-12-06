# vital-portal-teste

Prova de conceito — **ambiente de teste com dados fictícios**.

- `oauth/consent.html`: tela de login e autorização usada quando um aplicativo (como o Claude) se conecta ao conector de teste.
- `index.html`: portal de consulta somente leitura, com login individual.

Segurança:

- O código usa apenas a **chave publicável** do Supabase, que foi feita para ficar no navegador e não dá acesso a dados.
- O acesso aos dados é decidido pelo login de cada pessoa e pelas regras de segurança por linha (RLS) do banco.
- Este repositório não contém segredos, senhas, tokens nem dados reais.
