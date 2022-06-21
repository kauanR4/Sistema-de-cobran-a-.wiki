# 1.Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto de Sistema de Cobrança por Mensagem de Whatsapp, desenvolvido na disciplina do projeto de Sistema de Cobrança nos Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal professor da disciplina.
### 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
## 2. Visão dos Casos de Uso
![Untitled Diagram drawio (4)](https://user-images.githubusercontent.com/102622601/174868886-bd0d7e66-4545-4f8e-a719-453caae9a540.png)


### 2.1 Atores de Casos de Usos
| Ator | Descrição |
| ---  | ---       |
| Funcionário | O funcionário pode consulta os dados dos clientes inadimplentes | 
| Cliente     | O cliente recebera um lembrete como SMS, E-mail, Whatsapp e até carta, avisando como será a forma de pagamento se é por Via Pix, Boleto, Débito ou Crédito |
| Gerente | O Gerente poderá consulta os clientes inadimplentes |
### 2.2 Descrições de Casos de Uso
| Caso de Uso | Descrição |
| ---         | ---       |
| UC01 - Manter Cliente | Cadastrado no Sistema |
| UC02 - Forma de Pagamento | Pix, Boleto, Débito ou Crédito |
| UC03 - Forma de cobrança | Por mensagem via whatsapp |
| UC04 - Registrar lembrete | Registrar um novo lembrete para o determinado cliente |
| UC05 - Consulta Cliente | Fazer uma buscar pelo histórico de um cliente inadimplente |
| UC06 - Visualizar Fatura | Acessar fatura de um determinado cliente no Sistema |
| UC07 - Notificar Funcionário | Mandar um SMS, para os funcionários avisando o pagamento daquele cliente |
| UC08 - Registrar Data e Hora | Registrar uma nova data e hora, avisando o pagamento e o vencimento para aquele cliente |
| UC09 - Visualizar número de cobrança | Acessar o número de cobranças feita por aquele funcionário no Sistema |
| UC10 - Fazer Negociação | Realizar uma negociação com aquele cliente inadimplente |
# 3. Visão Lógica
## 3.1 Classe 
![Untitled Diagram drawio (3)](https://user-images.githubusercontent.com/102622601/174865553-b76d3170-9e67-43fe-ba3e-e442a8c9c2b3.png)


 