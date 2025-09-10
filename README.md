# Projeto de Modelagem de Banco de Dados: Oficina Mecânica

## 📖 Descrição do Projeto
Este projeto consiste na modelagem de um banco de dados relacional para um sistema de controle e gerenciamento de ordens de serviço de uma oficina mecânica. A estrutura foi projetada para gerenciar clientes, veículos, funcionários, serviços, peças e todo o fluxo de uma ordem de serviço, desde a emissão até a conclusão.


---

## 📝 Requisitos do Negócio (Narrativa)
O modelo de dados foi desenvolvido com base nos seguintes requisitos, extraídos da narrativa do negócio:

* **Clientes e Veículos:** Clientes levam seus veículos para serviços de conserto ou revisões. Cada cliente pode possuir múltiplos veículos.
* **Ordem de Serviço (OS):** Uma OS é o documento central que registra os serviços e peças necessárias.
    * Cada OS possui um número, data de emissão, valor total e status (ex: "Em Análise", "Em Execução", "Concluído").
    * A OS é associada a um cliente e um veículo específicos.
* **Serviços e Peças:** A OS é composta por um ou mais serviços e uma ou mais peças.
    * Um mesmo serviço ou peça pode estar em várias OSs.
* **Mecânicos/Funcionários:** Os serviços são executados por equipes de mecânicos.
    * Os mecânicos possuem código, nome, endereço e especialidade.
    * Uma OS é designada a uma equipe de mecânicos.


---

## 📊 Modelo de Dados (Diagrama Entidade-Relacionamento)
O modelo foi projetado utilizando o MySQL Workbench. A seguir, a descrição das principais entidades (tabelas) e os relacionamentos.

![Diagrama Entidade-Relacionamento](https://www.alleoliveira.com.br/tech/dio_bootcamp_suzano_analise_dados/modelagem_banco_dados_ordem_servico_oficina_mecanica_der.jpg)

### ✅ Soluções implementadas
- **Cliente** pode ser pessoa física (PF) ou jurídica (PJ), com CPF/CNPJ.  
- **Endereço** é uma entidade independente, permitindo associação a clientes e fornecedores.  
- **Veículos** vinculados a clientes, com placa única.  
- **Funcionários** possuem dados cadastrais e podem ter várias **especialidades**.  
- **Ordens de Serviço (OS)** registram datas, status, valores e vínculo com cliente e veículo.  
- **Associação N:N** entre OS e funcionários → cada OS pode ter vários mecânicos.  
- **Serviços** cadastrados em tabela própria, com valor de referência e prazo de garantia.  
- **Peças** com fornecedor, preço unitário e prazo de garantia.  
- **Associações N:N** entre OS e serviços/peças, armazenando quantidade, valores aplicados e validade da garantia.

### 🔑Entidades e Relacionamentos Chave

* `cliente` **e** `veiculo`: Relacionamento **1:N** (Um cliente pode ter N veículos). A tabela `veiculo` possui uma chave estrangeira para `cliente`.
* `ordemServico` **e** `cliente`/`veiculo`: Relacionamento **1:1** (Uma OS pertence a um único cliente e um único veículo).
* `ordemServico` **e** `servico`: Relacionamento **N:M** (Muitas OSs podem ter muitos serviços). Este relacionamento é resolvido pela tabela de junção `servicos_ordemServico`, que armazena a `quantidade` e o `valor` do serviço para aquela OS específica.
* `ordemServico` **e** `peca`: Relacionamento **N:M** (Muitas OSs podem ter muitas peças). Resolvido pela tabela de junção `pecas_ordemServico`, que também armazena a `quantidade` e o `valor_unitario` de cada peça.
* `funcionario` **e** `especialidade`: Relacionamento **N:M**. Resolvido pela tabela `funcionario_especialidade`.


### 🚀 Melhorias além da narrativa
Durante a modelagem, algumas melhorias foram propostas e aplicadas:

- **Tabela de especialidade** separada → evita erros de digitação e padroniza dados.  
- **Relacionamento N:N entre OS e Funcionário** substitui a ideia de “Equipe fixa”, tornando o modelo mais flexível.  
- **Garantia de peças e serviços controlada por data** diretamente nas tabelas de associação.  
- **Fornecedor de peças com endereço próprio**, garantindo integridade e rastreabilidade.  
- **Normalização das relações**: uso de tabelas associativas em todos os casos N:N.  


### 📝Observações sobre a Modelagem

* A modelagem está em **3FN (Terceira Forma Normal)**, evitando redundância e garantindo a integridade dos dados.
* O uso do tipo **`ENUM`** em colunas como `tipo_cliente` e `status` restringe os valores, garantindo a consistência.
* As tabelas de junção (`pecas_ordemServico` e `servicos_ordemServico`) são essenciais para registrar os valores dos itens no momento da transação, protegendo o histórico de vendas de futuras alterações de preço nas tabelas `peca` e `servico`.


---

## 🛠️ Tecnologias Utilizadas
* **Ferramenta de Modelagem:** MySQL Workbench
* **Linguagem de Banco de Dados:** SQL


---
## 👨‍💻 Autor
Projeto desenvolvido com dedicação por **Alle Oliveira** ([@alleoliveira](https://github.com/alleoliveira)) como exercício de modelagem de dados proposta pela **DIO** no BootCamp Suzano de Análise de Dados com Power BI.


---

## 📝 Licença
Este projeto está sob a licença MIT. Sinta-se à vontade para usar, modificar e contribuir.

