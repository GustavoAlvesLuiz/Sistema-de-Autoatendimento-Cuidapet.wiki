* Dificuldade: Garantir a validação robusta de todas as entradas do usuário para evitar que o programa quebre com dados inesperados (ex: digitar texto em um campo numérico).


* Solução: Foi criada uma função lerInt() que utiliza um loop while(true) com um bloco try-catch. Isso garante que a função só retorne quando o usuário fornecer um número inteiro válido, exibindo uma mensagem de erro amigável em caso de falha na conversão.


* Dificuldade: Manter um estado global consistente (faturamento e atendimentos) entre os diferentes fluxos (atendimento ao cliente e área restrita).


* Solução: A aplicação do padrão de projeto Singleton na classe Sistema resolveu essa questão. Ao garantir uma única instância, todos os pontos do código que precisam atualizar ou ler os totais do dia acessam a mesma fonte de dados, evitando inconsistências.
