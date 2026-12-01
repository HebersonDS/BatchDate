# BatchDate – Controle de Validade

## Sobre o projeto

O BatchDate é um sistema desenvolvido para auxiliar no controle de produtos e lotes, permitindo acompanhar quantidades em estoque e datas de validade.

O objetivo é facilitar a identificação de produtos próximos do vencimento, ajudando a reduzir perdas por produtos vencidos.

## Tecnologias utilizadas

- Java 21
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- HTML
- CSS
- JavaScript
- Maven

## Funcionalidades

- Cadastro e listagem de produtos.
- Edição e exclusão de produtos.
- Cadastro e consulta de lotes por produto.
- Exclusão de lotes.
- Associação de lotes aos produtos.
- Registro de entrada de mercadorias, somando a quantidade recebida ao lote existente.
- Alertas de lotes próximos do vencimento, com nome do produto, categoria, código do lote, quantidade e data de validade.
- Exportação dos dados de um produto e seus lotes em arquivo JSON.
- Validação de dados e tratamento de erros.

## Configuração do banco de dados

O projeto utiliza MySQL.

1. Inicie o MySQL pelo XAMPP ou WAMP.
2. Crie um banco de dados chamado `controle_validade`.
3. Confira as configurações no arquivo `application.properties`.

Configuração utilizada:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/controle_validade
spring.datasource.username=root
spring.datasource.password=
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

## Como executar

1. Abra o projeto no IntelliJ IDEA.
2. Inicie o MySQL pelo XAMPP ou WAMP.
3. Execute a aplicação Spring Boot.
4. Aguarde a inicialização do servidor.
5. Acesse o sistema pelo navegador:

`http://localhost:8080`

## Estrutura do projeto

- `controller`: recebe as requisições HTTP.
- `service`: contém as regras de negócio e validações.
- `repository`: realiza o acesso ao banco de dados.
- `model`: contém as entidades Produto e Lote.
- `dto`: organiza os dados utilizados nos alertas e na exportação.
- `exception`: realiza o tratamento de erros.
- `static`: contém os arquivos HTML, CSS e JavaScript da interface.

## Autor

Heberson Duarte de Souza

Projeto acadêmico desenvolvido para a disciplina de Desenvolvimento Back-end II.