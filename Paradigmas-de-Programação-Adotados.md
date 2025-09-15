* Programação Estruturada: O código é organizado em funções modulares (verPromocoes, finalizarCarrinho, etc.), o que torna o sistema mais legível, manutenível e fácil de depurar. Cada função tem uma responsabilidade única.


* Programação Orientada a Objetos (POO): Utilizamos classes para modelar as entidades do mundo real (Produto, Serviço, Carrinho). Isso ajuda a organizar o código e a representar dados e comportamentos de forma coesa.

  * Abstração: A classe Item é um exemplo de abstração, definindo uma estrutura comum para Produto e Serviço.

  * Encapsulamento: A classe Sistema encapsula os dados globais da aplicação (total faturado, clientes atendidos), protegendo-os de modificações indevidas e controlando o acesso através de uma instância única (Singleton).