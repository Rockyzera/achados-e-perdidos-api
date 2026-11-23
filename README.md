# API de Achados e Perdidos

API REST para registrar itens perdidos e encontrados e ajudar a organizar as informações necessárias para que eles possam ser identificados e recuperados. Cada registro informa o que aconteceu, quando e onde, e como entrar em contato.

## O problema que a API busca resolver

Quando alguém perde um objeto ou encontra algo que pertence a outra pessoa, pode ser difícil reunir e consultar as informações em um só lugar. Esta API oferece uma forma organizada de registrar esses casos e acompanhar seu andamento.

## O que é possível fazer

- Cadastrar, consultar, atualizar e excluir itens perdidos ou encontrados.
- Cadastrar, consultar, atualizar e excluir categorias, como documentos, eletrônicos e acessórios.
- Cadastrar, consultar, atualizar e excluir locais, com cidade e estado.
- Associar cada item a uma categoria e a um local já cadastrados.
- Acompanhar se o item está aberto, em contato, resolvido ou cancelado.
- Consultar e experimentar as operações pela documentação interativa do Swagger.

## Como funciona

O sistema organiza os dados em três partes:

- **Item:** nome e descrição do objeto, tipo (`PERDIDO` ou `ENCONTRADO`), data da ocorrência, informações de contato e status.
- **Categoria:** classificação do objeto, por exemplo, documentos ou eletrônicos.
- **Local:** lugar relacionado à ocorrência, com nome, detalhes, cidade e estado.

Cada item precisa estar ligado a uma categoria e a um local. Uma categoria ou local pode ser usado em vários itens.

## Regras de negócio em linguagem simples

1. **Um item começa como “ABERTO”.** Esse é o status inicial quando o registro é criado.
2. **O status segue um caminho definido.** Um item aberto pode passar para “EM_CONTATO” ou “CANCELADO”. Quando já está em contato, pode passar para “RESOLVIDO” ou “CANCELADO”. Um item resolvido ou cancelado não pode mudar de status novamente.
3. **A data da ocorrência não pode ser futura.** Ela deve ser hoje ou uma data anterior.
4. **O nome de cada categoria deve ser único.** Por exemplo, não é possível cadastrar “Eletrônicos” duas vezes, mesmo que uma versão esteja escrita com maiúsculas diferentes.
5. **Não se pode excluir uma categoria ou um local que esteja sendo usado por um item.** Isso evita deixar registros incompletos.
6. **Para cadastrar um item, a categoria e o local informados precisam existir.** A API verifica os identificadores enviados.
7. **Os dados obrigatórios e o e-mail de contato são validados.** Por exemplo, o nome do item e a descrição não podem ficar vazios.

## Endpoints principais

Todas as rotas começam com `/api` e recebem ou retornam dados em JSON.

| Recurso | Rota | Operações |
| --- | --- | --- |
| Itens | `/api/itens` | `GET` lista; `POST` cadastra; `GET /{id}` consulta; `PUT /{id}` atualiza; `DELETE /{id}` exclui. |
| Status do item | `/api/itens/{id}/status` | `PATCH` altera o status respeitando as regras acima. |
| Categorias | `/api/categorias` | `GET` lista; `POST` cadastra; `GET /{id}` consulta; `PUT /{id}` atualiza; `DELETE /{id}` exclui se não estiver em uso. |
| Locais | `/api/locais` | `GET` lista; `POST` cadastra; `GET /{id}` consulta; `PUT /{id}` atualiza; `DELETE /{id}` exclui se não estiver em uso. |

No total, a API oferece 16 operações. Os cadastros retornam `201 Created`; exclusões bem-sucedidas retornam `204 No Content`. Em geral, dados inválidos retornam `400`, recursos inexistentes `404` e conflitos com regras de negócio `409`.

## Tecnologias utilizadas

- **Java 21**
- **Spring Boot 4.1.2**
- **Spring Web MVC** para as rotas REST
- **Spring Data JPA / Hibernate** para persistência e mapeamento objeto-relacional
- **Bean Validation** para validação dos dados
- **PostgreSQL** como banco de dados relacional
- **Springdoc OpenAPI / Swagger UI** para documentar e testar a API
- **Maven Wrapper** para executar o Maven sem instalação global

## Como executar localmente

### Pré-requisitos

- JDK 21 instalado e disponível no `PATH` (`java -version` para conferir).
- PostgreSQL instalado e em execução.
- Um banco chamado `db_achados_e_perdidos` criado no PostgreSQL.

### Iniciar no Windows com PowerShell

Clone o repositório e entre na pasta do projeto:

```powershell
git clone https://github.com/Rockyzera/achados-e-perdidos-api.git
cd achados-e-perdidos-api
```

Configure as credenciais do seu PostgreSQL na janela atual do PowerShell e inicie a aplicação:

```powershell
$env:DB_USERNAME = "postgres"
$env:DB_PASSWORD = "SUA_SENHA_DO_POSTGRES"
.\mvnw.cmd spring-boot:run
```

`DB_USERNAME` e `DB_PASSWORD` devem corresponder à sua configuração local do PostgreSQL. Não compartilhe nem envie sua senha ao GitHub. Se necessário, a URL pode ser definida com `DB_URL`; por padrão, a aplicação usa `jdbc:postgresql://localhost:5432/db_achados_e_perdidos`.

Durante o desenvolvimento, o Hibernate cria ou atualiza as tabelas do banco com base nas entidades da aplicação.

## Documentação interativa

Com a aplicação em execução, abra:

- Swagger UI: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
- Especificação OpenAPI em JSON: [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs)

Para cadastrar um item pelo Swagger, primeiro crie uma categoria e um local. Use os IDs retornados por esses cadastros ao criar o item. A raiz `http://localhost:8080/` não possui uma página inicial; receber `404` nesse endereço é esperado.

## Organização do código

- `controller`: recebe as requisições HTTP.
- `service`: aplica as regras de negócio.
- `repository`: acessa o banco de dados.
- `model`: representa as entidades e os tipos do domínio.
- `dto`: define os dados recebidos e enviados pela API.
- `exception`: centraliza o tratamento de erros.
- `config`: contém configurações, incluindo OpenAPI.
