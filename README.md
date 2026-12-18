# API de Autenticação

API REST responsável pelo cadastro e pela autenticação de usuários do sistema Web Agenda. Desenvolvida em Java com Spring Boot, ela mantém usuários e perfis em um banco MySQL, valida as credenciais e emite tokens JWT utilizados no acesso à API de tarefas.

| Repositório | Papel no sistema |
| --- | --- |
| [api-autenticacao](https://github.com/Safforcks/api-autenticacao) | Cadastra contas, verifica credenciais e emite o token de acesso. |
| [api-tarefas](https://github.com/Safforcks/api-tarefas) | Valida o token recebido e executa as operações de tarefas no PostgreSQL. |
| [web-agenda](https://github.com/Safforcks/web-agenda) | Apresenta os formulários, mantém a sessão no navegador e consome as duas APIs. |

Este README descreve o funcionamento implementado nos repositórios, incluindo regras, contratos HTTP, persistência, configuração e execução.

## Sumário

- [Objetivo e funcionalidades](#objetivo-e-funcionalidades)
- [Arquitetura e fluxo de integração](#arquitetura-e-fluxo-de-integração)
- [Tecnologias e versões](#tecnologias-e-versões)
- [Organização do código](#organização-do-código)
- [Regras de cadastro e autenticação](#regras-de-cadastro-e-autenticação)
- [Endpoints e exemplos](#endpoints-e-exemplos)
- [Validação e tratamento de erros](#validação-e-tratamento-de-erros)
- [Hash de senha e token JWT](#hash-de-senha-e-token-jwt)
- [Banco de dados e relacionamentos](#banco-de-dados-e-relacionamentos)
- [Configuração da aplicação](#configuração-da-aplicação)
- [Infraestrutura Docker](#infraestrutura-docker)
- [Como executar](#como-executar)
- [Integração com os outros repositórios](#integração-com-os-outros-repositórios)
- [Testes automatizados](#testes-automatizados)
- [Documentação Swagger e OpenAPI](#documentação-swagger-e-openapi)
- [Consultas administrativas e diagnóstico](#consultas-administrativas-e-diagnóstico)
- [Telas da integração](#telas-da-integração)
- [Fontes e referências](#fontes-e-referências)

## Objetivo e funcionalidades

A API concentra a identificação das contas utilizadas no Web Agenda. O cliente envia os dados de cadastro ou as credenciais de login; o serviço aplica as regras correspondentes e devolve uma resposta JSON.

| Funcionalidade | Comportamento |
| --- | --- |
| Criar usuário | Recebe nome, e-mail e senha, valida os campos e persiste a conta. |
| Impedir e-mail repetido | Consulta o e-mail antes do cadastro e utiliza uma restrição de unicidade no banco. |
| Associar perfil | Vincula toda nova conta ao perfil `Operador`. |
| Criar o perfil inicial | Persiste `Operador` durante o cadastro caso esse perfil ainda não exista. |
| Processar senha | Calcula o hash SHA-256 antes de armazenar ou comparar a senha. |
| Autenticar | Confere o e-mail e a senha e retorna dados públicos do usuário. |
| Emitir JWT | Gera um token assinado com identificação, perfil, emissão e expiração. |
| Tratar erros de entrada e negócio | Devolve os formatos definidos pelo `GlobalExceptionHandler`. |
| Documentar os endpoints | Disponibiliza Swagger UI e especificação OpenAPI. |

O controller expõe somente duas operações de negócio: **criação de conta** e **autenticação**. O perfil é gerenciado internamente nesse fluxo; não há endpoints de administração de perfis, listagem de usuários, alteração de senha, recuperação de conta ou exclusão de usuário.

Os dois endpoints são públicos: o usuário não precisa ter um token para criar uma conta ou fazer login.

## Arquitetura e fluxo de integração

### Responsabilidades internas

| Camada | Responsabilidade |
| --- | --- |
| Controller | Recebe o JSON, aciona Bean Validation, chama o serviço e define o status de sucesso. |
| DTOs | Definem os campos dos pedidos e das respostas. |
| Serviço | Aplica as regras de negócio, calcula o hash e gera o JWT. |
| Repositórios | Consultam e persistem entidades por meio do Spring Data JPA. |
| Entidades | Mapeiam as tabelas de usuários e perfis. |
| Handler global | Converte as exceções tratadas em respostas HTTP. |
| Configurações | Definem CORS, metadados OpenAPI e parâmetros de execução. |

Os repositórios estendem `JpaRepository`. Métodos como `findByEmail` e `findByNome` utilizam consultas derivadas do nome pelo Spring Data JPA. O acesso ao MySQL é realizado por Hibernate e pelo driver JDBC MySQL Connector/J.

### Fluxo entre os projetos

```mermaid
sequenceDiagram
    participant Web as Web Agenda
    participant Auth as API de autenticação
    participant Banco as Banco de usuários
    participant Tarefas as API de tarefas
    Web->>Auth: Enviar credenciais
    Auth->>Banco: Consultar usuário e perfil
    Banco-->>Auth: Dados da conta
    Auth->>Auth: Conferir hash e assinar JWT
    Auth-->>Web: Dados públicos e accessToken
    Web->>Tarefas: Requisição com Bearer token
    Tarefas->>Tarefas: Validar assinatura e expiração
    Tarefas-->>Web: Resultado da operação
```

O token é transportado pelo front-end. A API de autenticação não encaminha tarefas à outra API, e a API de tarefas valida o JWT localmente com a mesma chave configurada para assinatura.

Os bancos são independentes: a autenticação utiliza MySQL e as tarefas utilizam PostgreSQL.

## Tecnologias e versões

As versões abaixo correspondem ao `pom.xml`, ao Maven Wrapper e aos arquivos Docker do repositório.

| Tecnologia | Versão/configuração | Uso |
| --- | --- | --- |
| Java | 21 | Linguagem e execução da aplicação. |
| Spring Boot | 4.1.2 | Inicialização, configuração e integração das dependências. |
| Spring Web MVC | `spring-boot-starter-webmvc` | Controller REST e serialização HTTP/JSON. |
| Spring Data JPA | `spring-boot-starter-data-jpa` | Repositórios e persistência de entidades. |
| Hibernate | Gerenciado pelo Spring Boot | Mapeamento relacional e atualização do esquema. |
| Bean Validation | `spring-boot-starter-validation` | Validação declarativa dos DTOs. |
| MySQL Connector/J | Versão gerenciada pelo Spring Boot | Driver JDBC do banco principal. |
| MySQL | Imagem `mysql:8.4` | Persistência das contas e dos perfis. |
| JJWT | 0.9.1 | Construção e assinatura dos tokens JWT. |
| JAXB API | 2.4.0-b180830.0359 | Dependência declarada no projeto. |
| springdoc-openapi | 3.2.0 | OpenAPI e Swagger UI. |
| Lombok | Versão gerenciada pelo Spring Boot | Geração de métodos das entidades com `@Data`. |
| H2 | Versão gerenciada pelo Spring Boot | Banco em memória utilizado no perfil de testes. |
| JavaFaker | 1.0.2 | Geração de dados nos testes automatizados. |
| Maven Wrapper | Wrapper 3.3.4; Maven 3.10.1 | Build pela configuração versionada. |
| Docker build | `maven:3.9-eclipse-temurin-21` | Compilação da imagem da API. |
| Docker runtime | `eclipse-temurin:21-jre` | Execução do JAR no contêiner. |
| phpMyAdmin | Imagem `phpmyadmin:5.2-apache` | Administração visual do MySQL. |

A API de autenticação implementa a emissão de JWT no próprio serviço. A configuração de resource server com Spring Security pertence ao repositório `api-tarefas`.

## Organização do código

O pacote principal é `br.com.software.api_autenticacao`.

| Arquivo/local | Responsabilidade |
| --- | --- |
| [ApiAutenticacaoApplication.java](src/main/java/br/com/software/api_autenticacao/ApiAutenticacaoApplication.java) | Ponto de entrada do Spring Boot. |
| [controllers/UsuarioController.java](src/main/java/br/com/software/api_autenticacao/controllers/UsuarioController.java) | Rotas de criação e autenticação. |
| [services/UsuarioService.java](src/main/java/br/com/software/api_autenticacao/services/UsuarioService.java) | Cadastro, conferência de credenciais, hash e JWT. |
| [dtos](src/main/java/br/com/software/api_autenticacao/dtos) | Records de requisição e resposta. |
| [entities/Usuario.java](src/main/java/br/com/software/api_autenticacao/entities/Usuario.java) | Mapeamento da conta. |
| [entities/Perfil.java](src/main/java/br/com/software/api_autenticacao/entities/Perfil.java) | Mapeamento do perfil. |
| [repositories/UsuarioRepository.java](src/main/java/br/com/software/api_autenticacao/repositories/UsuarioRepository.java) | Persistência e busca de usuário por e-mail. |
| [repositories/PerfilRepository.java](src/main/java/br/com/software/api_autenticacao/repositories/PerfilRepository.java) | Persistência e busca de perfil por nome. |
| [exceptions](src/main/java/br/com/software/api_autenticacao/exceptions) | Exceções de e-mail duplicado e acesso negado. |
| [handlers/GlobalExceptionHandler.java](src/main/java/br/com/software/api_autenticacao/handlers/GlobalExceptionHandler.java) | Respostas de erro tratadas. |
| [config/CorsConfig.java](src/main/java/br/com/software/api_autenticacao/config/CorsConfig.java) | Origem e métodos permitidos para chamadas do navegador. |
| [config/SwaggerConfig.java](src/main/java/br/com/software/api_autenticacao/config/SwaggerConfig.java) | Metadados da documentação OpenAPI. |
| [application.yaml](src/main/resources/application.yaml) | Configuração padrão: porta, MySQL, JPA, CORS e JWT. |
| [application-test.yaml](src/main/resources/application-test.yaml) | Configuração H2 para os testes. |
| [ApiAutenticacaoApplicationTests.java](src/test/java/br/com/software/api_autenticacao/ApiAutenticacaoApplicationTests.java) | Testes HTTP com MockMvc e H2. |
| [Dockerfile](Dockerfile) e [docker-compose.yml](docker-compose.yml) | Build e execução dos serviços. |
| [pom.xml](pom.xml) | Dependências e plugins Maven. |

## Regras de cadastro e autenticação

### Regras dos campos

| Campo | Validação no DTO | Restrição da entidade/banco |
| --- | --- | --- |
| `nome` | Obrigatório, não pode estar em branco, de 6 a 150 caracteres. | Coluna obrigatória com limite de 150 caracteres. |
| `email` | Obrigatório, não pode estar em branco, endereço de e-mail válido. | Coluna obrigatória, única, com limite de 100 caracteres. |
| `senha` | Obrigatória, mínimo de 8 caracteres, com minúscula, maiúscula, número e símbolo/pontuação; utiliza `\S` para impedir espaços em branco reconhecidos pela regex. | A coluna recebe o hash, com limite de 100 caracteres. |

O DTO de autenticação valida o e-mail e a senha com as mesmas regras desses campos no cadastro. O nome faz parte apenas da criação de conta.

A regex de senha utilizada nos dois DTOs, apresentada como expressão regular, é:

```regex
(?=.*\p{Ll})(?=.*\p{Lu})(?=.*[0-9])(?=.*[\p{P}\p{S}])\S{8,}
```

No literal Java do código-fonte, as barras invertidas aparecem duplicadas. A expressão exige letras minúsculas e maiúsculas pelas categorias Unicode, números de `0` a `9` e pelo menos um caractere de pontuação ou símbolo.

O limite de 100 caracteres do e-mail está no mapeamento da entidade; o DTO não declara `@Size(max = 100)` nesse campo. A validação de entrada e a restrição de armazenamento são, portanto, verificações distintas.

### Cadastro

1. O Spring valida o `CriarUsuarioRequest` por causa de `@Valid`.
2. O serviço consulta `findByEmail` com o e-mail recebido.
3. Se o e-mail já existir, lança `EmailJaCadastradoException`.
4. Calcula o hash da senha.
5. Procura o perfil com nome `Operador`.
6. Se necessário, cria e salva esse perfil.
7. Associa o usuário ao perfil e persiste a conta.
8. Devolve os dados públicos do cadastro com `201 Created`.

O cliente não escolhe o ID nem o perfil. O ID é gerado pela persistência e o perfil atribuído pelo fluxo é sempre `Operador`.

O serviço utiliza os valores recebidos sem executar `trim()` ou normalização para minúsculas. A comparação de e-mails feita pelo banco também depende de sua configuração de collation.

### Autenticação

1. O Spring valida o `AutenticarUsuarioRequest`.
2. O serviço busca a conta pelo e-mail.
3. Calcula o hash SHA-256 da senha recebida.
4. Compara o resultado com o hash armazenado.
5. Se a conta existir e os hashes coincidirem, gera o JWT e devolve `200 OK`.
6. Caso contrário, lança `AcessoNegadoExpection`.

E-mail inexistente e senha incorreta produzem a mesma mensagem de acesso negado. Uma senha que não atende à regra de composição é rejeitada pela validação antes da conferência das credenciais.

O cadastro não faz login automaticamente. A resposta de criação não possui `accessToken`; o token é obtido pela operação de autenticação.

## Endpoints e exemplos

Base local:

```text
http://localhost:8082/api/v1/usuario
```

| Método | Caminho completo | Corpo de entrada | Sucesso |
| --- | --- | --- | --- |
| `POST` | `/api/v1/usuario/criar` | `CriarUsuarioRequest` | `201 Created` e `CriarUsuarioResponse`. |
| `POST` | `/api/v1/usuario/autenticar` | `AutenticarUsuarioRequest` | `200 OK` e `AutenticarUsuarioResponse`. |

Utilize `Content-Type: application/json`. Nenhuma dessas duas chamadas exige Bearer token.

Os dados abaixo são fictícios. IDs e horários são ilustrativos.

### Criar usuário

```json
{
  "nome": "Ana Souza",
  "email": "ana@example.com",
  "senha": "Agenda123!"
}
```

Exemplo em Bash:

```bash
curl -i -X POST http://localhost:8082/api/v1/usuario/criar \
  -H 'Content-Type: application/json' \
  -d '{"nome":"Ana Souza","email":"ana@example.com","senha":"Agenda123!"}'
```

Exemplo de resposta `201 Created`:

```json
{
  "mensagem": "Usuário cadastrado com sucesso",
  "usuarioId": 1,
  "nome": "Ana Souza",
  "email": "ana@example.com",
  "perfil": "Operador",
  "dataHoraCadastro": "2026-12-18T09:00:00"
}
```

| Campo retornado | Significado |
| --- | --- |
| `mensagem` | Resultado do cadastro. |
| `usuarioId` | ID gerado para o usuário. |
| `nome` e `email` | Dados públicos da conta. |
| `perfil` | Nome do perfil associado. |
| `dataHoraCadastro` | Horário obtido pelo serviço ao montar a resposta. |

### Autenticar usuário

```json
{
  "email": "ana@example.com",
  "senha": "Agenda123!"
}
```

Exemplo em Bash:

```bash
curl -i -X POST http://localhost:8082/api/v1/usuario/autenticar \
  -H 'Content-Type: application/json' \
  -d '{"email":"ana@example.com","senha":"Agenda123!"}'
```

Exemplo de resposta `200 OK`:

```json
{
  "mensagem": "Usuário autenticado com sucesso.",
  "usuarioId": 1,
  "nome": "Ana Souza",
  "email": "ana@example.com",
  "perfil": "Operador",
  "dataHoraAcesso": "2026-12-18T09:05:00",
  "accessToken": "TOKEN_JWT_RETORNADO_PELA_API"
}
```

`TOKEN_JWT_RETORNADO_PELA_API` é um marcador no exemplo. Para realizar chamadas protegidas, copie o valor real de `accessToken` retornado pela sua execução.

A resposta não contém a senha nem seu hash.

### Consumir pelo PowerShell

Exemplo equivalente de autenticação:

```powershell
$corpoLogin = @{
    email = "ana@example.com"
    senha = "Agenda123!"
} | ConvertTo-Json

$respostaLogin = Invoke-RestMethod -Method Post -Uri "http://localhost:8082/api/v1/usuario/autenticar" -ContentType "application/json" -Body $corpoLogin
```

O token recebido fica disponível em `$respostaLogin.accessToken`.

## Validação e tratamento de erros

O [GlobalExceptionHandler](src/main/java/br/com/software/api_autenticacao/handlers/GlobalExceptionHandler.java) usa `@RestControllerAdvice` para tratar três categorias:

| Situação | Exceção | Status | Corpo |
| --- | --- | --- | --- |
| E-mail já cadastrado | `EmailJaCadastradoException` | `409 Conflict` | Objeto com `tipo` e `mensagem`. |
| Credenciais incorretas | `AcessoNegadoExpection` | `401 Unauthorized` | Objeto com `tipo` e `mensagem`. |
| Campos que violam as anotações de validação | `MethodArgumentNotValidException` | `400 Bad Request` | Array de objetos com `tipo` e `mensagem`. |

### E-mail repetido

```json
{
  "tipo": "email",
  "mensagem": "O email informado já está cadastrado. Tente outro."
}
```

### Credenciais incorretas

```json
{
  "tipo": "erro",
  "mensagem": "Acesso negado. Usuário inválido."
}
```

### Erros de validação

Exemplo com uma violação:

```json
[
  {
    "tipo": "senha",
    "mensagem": "A senha deve conter pelo menos 1 letra minúscula, 1 letra maiúscula, 1 número, 1 caractere especial e pelo menos 8 caracteres."
  }
]
```

O array pode conter vários itens, inclusive mais de uma violação para o mesmo campo. O handler utiliza o nome do campo em `tipo` quando o erro é um `FieldError`.

As mensagens do nome incluem `O nome do usuário é obrigatório.` e `O nome do usuário deve ter de 6 a 150 caracteres.`. Para e-mail, há mensagens de obrigatoriedade e formato inválido.

Outras falhas, como JSON malformado, indisponibilidade do banco ou violação de uma restrição fora dessas três categorias, seguem o tratamento padrão do framework. O handler atual não define um formato próprio para todas as exceções.

## Hash de senha e token JWT

### Processamento da senha

O método `criptografarSenha` de `UsuarioService` implementa esta sequência:

1. Converte a senha em bytes UTF-8.
2. Obtém `MessageDigest.getInstance("SHA-256")`.
3. Calcula o digest.
4. Converte os bytes em hexadecimal com `HexFormat.of().formatHex`.

O hash SHA-256 possui 32 bytes, representados por 64 caracteres hexadecimais. O nome do método no código utiliza “criptografar”, mas a operação executada é um hash unidirecional.

O mesmo processamento é aplicado à senha do login. A implementação não adiciona um salt ao valor antes do digest.

### Conteúdo do token

| Elemento | Valor no projeto |
| --- | --- |
| Algoritmo de assinatura | `HS256`. |
| Chave | Propriedade `jwt.secret`. |
| `sub` | E-mail do usuário autenticado. |
| `role` | Nome do perfil, como `Operador`. |
| `iat` | Instante de emissão. |
| `exp` | Instante de expiração. |
| Duração configurada | `jwt.expiration = 3600000` milissegundos: uma hora. |

O serviço calcula a expiração com `Instant.now().plusMillis(jwtExpiration)`. Os claims temporais do JWT são serializados pelo formato da biblioteca; a configuração da duração está expressa em milissegundos.

O token é assinado e não inclui a senha ou o hash. Ele não é persistido em uma tabela de sessões. O projeto não expõe refresh token, endpoint de logout ou mecanismo de revogação.

No acesso à API de tarefas, o cliente envia:

```http
Authorization: Bearer SEU_TOKEN_JWT
```

O perfil incluído no token é uma informação da conta. A API de tarefas atual exige autenticação, sem condições de autorização por perfil nos endpoints.

## Banco de dados e relacionamentos

### Banco principal

| Propriedade | Configuração padrão |
| --- | --- |
| SGBD | MySQL 8.4 no Compose. |
| Banco | `bd-autenticacao` |
| Usuário local | `software` |
| Senha local de desenvolvimento | `software` |
| Host para execução da API na máquina | `localhost` |
| Porta publicada | `3307` |
| Host dentro da rede Docker | `mysql` |
| Porta interna do MySQL | `3306` |
| Driver JDBC | `com.mysql.cj.jdbc.Driver` |

URL da configuração padrão:

```text
jdbc:mysql://localhost:3307/bd-autenticacao?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=America/Sao_Paulo
```

O Compose cria o banco durante a inicialização de um volume novo. Na aplicação, `spring.jpa.hibernate.ddl-auto: update` determina a criação ou atualização do esquema a partir das entidades.

O projeto não depende de execução manual de um `schema.sql`. Os mapeamentos abaixo são a referência do modelo no código; estruturas auxiliares de geração de IDs podem ser criadas pelo Hibernate.

### Tabela de perfis

Entidade: [Perfil.java](src/main/java/br/com/software/api_autenticacao/entities/Perfil.java). Tabela: `perfis`.

| Coluna | Tipo Java | Mapeamento |
| --- | --- | --- |
| `id` | `Integer` | Chave primária; geração `GenerationType.AUTO`. |
| `nome` | `String` | Até 25 caracteres; obrigatório e único. |

O nome `Operador` é utilizado pelo serviço no cadastro de contas.

### Tabela de usuários

Entidade: [Usuario.java](src/main/java/br/com/software/api_autenticacao/entities/Usuario.java). Tabela: `usuarios`.

| Coluna | Tipo Java | Mapeamento |
| --- | --- | --- |
| `id` | `Integer` | Chave primária; geração `GenerationType.AUTO`. |
| `nome` | `String` | Até 150 caracteres; obrigatório. |
| `email` | `String` | Até 100 caracteres; obrigatório e único. |
| `senha` | `String` | Até 100 caracteres; obrigatório; recebe o hash SHA-256. |
| `perfil_id` | Referência a `Perfil` | Associação `@ManyToOne`, com `@JoinColumn(nullable = false)`. |

Um perfil pode estar associado a vários usuários. Cada usuário referencia um perfil obrigatório por `perfil_id`.

Os campos `dataHoraCadastro` e `dataHoraAcesso` existem nos DTOs de resposta e são preenchidos com `LocalDateTime.now()` pelo serviço. As entidades atuais não possuem colunas que persistam esses horários como histórico de cadastro ou acesso.

### Separação em relação ao banco de tarefas

A tabela de tarefas está no PostgreSQL da `api-tarefas`. O campo `usuario` dessa tabela é uma string que recebe o e-mail enviado no corpo da requisição.

Não há chave estrangeira entre esse campo e `usuarios.email` do MySQL. A integração de acesso ocorre pelo token; os bancos permanecem separados.

### Banco dos testes

O arquivo [application-test.yaml](src/main/resources/application-test.yaml) configura:

| Propriedade | Valor |
| --- | --- |
| Driver | `org.h2.Driver` |
| URL | `jdbc:h2:mem:bd-autenticacao;DB_CLOSE_DELAY=-1` |
| Usuário/senha | `software` / `software` |
| Configuração do esquema | `ddl-auto: update` |
| Ativação nos testes | `@ActiveProfiles("test")` |

Os testes usam esse banco em memória. O MySQL permanece como banco da execução padrão e dos contêineres.

## Configuração da aplicação

As propriedades padrão estão em [src/main/resources/application.yaml](src/main/resources/application.yaml).

| Propriedade | Valor/configuração atual | Finalidade |
| --- | --- | --- |
| `server.port` | `8082` | Porta HTTP da API. |
| `spring.application.name` | `api-autenticacao` | Identificação da aplicação. |
| `spring.datasource.url` | URL MySQL em `localhost:3307` | Conexão da execução na máquina. |
| `spring.datasource.username` | `software` | Usuário do banco. |
| `spring.datasource.password` | `software` | Senha local configurada. |
| `spring.datasource.driver-class-name` | `com.mysql.cj.jdbc.Driver` | Driver MySQL. |
| `spring.jpa.hibernate.ddl-auto` | `update` | Atualização do esquema a partir das entidades. |
| `spring.jpa.show-sql` | `true` | Exibição das instruções SQL. |
| `spring.jpa.properties.hibernate.format_sql` | `true` | Formatação do SQL nos logs. |
| `cors.enable` | `http://localhost:4200` | Origem do front-end permitida pelo CORS. |
| `jwt.secret` | Chave definida na configuração do serviço | Assinatura dos tokens. |
| `jwt.expiration` | `3600000` | Duração do token em milissegundos. |

O valor da chave de assinatura não é reproduzido nos exemplos deste documento.

O Compose sobrescreve `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD` no serviço `api`. Dentro do contêiner, a URL aponta para `mysql:3306`, pois `localhost` indicaria o próprio contêiner da aplicação.

### CORS

A classe `CorsConfig` aplica as regras a `/**`:

| Configuração | Valor |
| --- | --- |
| Origem | Propriedade `cors.enable`. |
| Métodos permitidos | `POST`, `PUT`, `DELETE` e `GET`. |
| Cabeçalhos permitidos | `*`. |

O cliente local utiliza `http://localhost:4200`. Protocolo, host e porta fazem parte da origem considerada pelo navegador; acessar o front-end por `127.0.0.1` não representa a mesma origem que `localhost`.

CORS controla o acesso do navegador às respostas. A conferência das credenciais continua sendo responsabilidade do serviço de autenticação.

## Infraestrutura Docker

O [docker-compose.yml](docker-compose.yml) define o projeto `api-autenticacao` com três serviços:

| Serviço | Imagem/build | Porta da máquina → contêiner | Função |
| --- | --- | --- | --- |
| `mysql` | `mysql:8.4` | `3307 → 3306` | Armazenar usuários e perfis. |
| `api` | Build do Dockerfile local | `8082 → 8082` | Executar a aplicação Java. |
| `phpmyadmin` | `phpmyadmin:5.2-apache` | `5053 → 80` | Administrar visualmente o MySQL. |

Todos compartilham a rede `autenticacao_network`, com driver `bridge`, e utilizam `restart: unless-stopped`.

### Volumes e saúde dos serviços

| Recurso | Configuração |
| --- | --- |
| `mysql_data` | Montado em `/var/lib/mysql`; preserva os arquivos do banco. |
| `phpmyadmin_sessions` | Montado em `/sessions`; preserva as sessões do phpMyAdmin. |
| Health check MySQL | Abre conexão e executa `SELECT 1` com o usuário configurado. |
| Health check phpMyAdmin | Verifica a resposta HTTP da página inicial. |
| Dependência de inicialização | API e phpMyAdmin aguardam o MySQL ficar saudável. |

No MySQL, o intervalo é de 10 segundos, timeout de 5 segundos, 10 tentativas e período inicial de 60 segundos. No phpMyAdmin, o intervalo é de 30 segundos, timeout de 10 segundos, 5 tentativas e período inicial de 30 segundos.

O serviço `api` não possui health check próprio no Compose. O estado saudável do banco indica disponibilidade para conexão; a aplicação ainda executa sua inicialização e o processamento do esquema.

### Build da imagem

O Dockerfile utiliza dois estágios:

1. Compila o código com Maven e Java 21, executando `mvn -B package`.
2. Copia o JAR para uma imagem Java 21 JRE e o executa como o usuário de sistema `appuser`, UID `10001`.

O JAR de origem é `target/api-autenticacao-0.0.1-SNAPSHOT.jar`, copiado para `/app/app.jar`.

O comando de build não inclui `-DskipTests`: os testes fazem parte da construção da imagem.

## Como executar

### Pré-requisitos

| Forma de execução | Requisitos |
| --- | --- |
| Aplicação e banco em contêineres | Git, Docker em execução e Docker Compose. |
| Aplicação na máquina e banco em contêiner | Git, JDK 21, Docker e Docker Compose. |
| Testes locais | JDK 21 e Maven Wrapper do projeto. |

A primeira execução precisa de acesso à internet para baixar imagens, distribuição Maven e dependências.

### Opção 1: executar tudo com Docker

```bash
git clone https://github.com/Safforcks/api-autenticacao.git
cd api-autenticacao
docker compose up -d --build
```

Verifique o estado e acompanhe os logs:

```bash
docker compose ps
docker compose logs --tail=80 api
docker compose logs --tail=80 mysql
```

Depois de a aplicação iniciar, abra:

| Recurso | Endereço |
| --- | --- |
| Swagger UI | [http://localhost:8082/swagger-ui/index.html](http://localhost:8082/swagger-ui/index.html) |
| OpenAPI JSON | [http://localhost:8082/v3/api-docs](http://localhost:8082/v3/api-docs) |
| phpMyAdmin | [http://localhost:5053](http://localhost:5053) |

A raiz `http://localhost:8082/` não é uma página inicial definida pelo controller. Os endpoints de negócio ficam sob `/api/v1/usuario`.

O phpMyAdmin recebe pelo Compose o host `mysql`, porta `3306` e usuário/senha `software` / `software`.

### Opção 2: executar o Java na máquina

Na raiz do projeto, inicie somente o banco e a ferramenta de administração:

```bash
docker compose up -d mysql phpmyadmin
```

Confira o JDK e execute a aplicação.

Linux/macOS:

```bash
java -version
chmod +x mvnw
./mvnw spring-boot:run
```

Windows/PowerShell:

```powershell
java -version
.\mvnw.cmd spring-boot:run
```

A configuração padrão utiliza `localhost:3307` para acessar o banco publicado pelo Docker.

Se o contêiner `api` já estiver rodando, encerre-o com `docker compose stop api` antes de iniciar o processo Java na mesma porta `8082`.

### Gerar e executar o JAR

Linux/macOS:

```bash
./mvnw clean package
java -jar target/api-autenticacao-0.0.1-SNAPSHOT.jar
```

Windows/PowerShell:

```powershell
.\mvnw.cmd clean package
java -jar target/api-autenticacao-0.0.1-SNAPSHOT.jar
```

O empacotamento executa os testes. Para a execução normal do JAR, mantenha o MySQL disponível conforme a configuração da aplicação.

### Encerrar os serviços

Para uma execução Java no terminal, use `Ctrl+C`. Para os contêineres:

```bash
docker compose down
```

Os volumes nomeados são mantidos. O comando `docker compose down -v` também remove esses volumes e apaga os dados persistidos do ambiente correspondente.

## Integração com os outros repositórios

### Web Agenda

Os componentes [CriarUsuario](https://github.com/Safforcks/web-agenda/blob/main/src/app/components/pages/criar-usuario/criar-usuario.ts) e [AutenticarUsuario](https://github.com/Safforcks/web-agenda/blob/main/src/app/components/pages/autenticar-usuario/autenticar-usuario.ts) enviam as requisições de cadastro e login para `http://localhost:8082/api/v1/usuario`.

Após autenticar, o Angular salva a resposta JSON na chave `usuario` do `sessionStorage`. A navbar lê `nome`, `email` e `perfil`; as operações de tarefas leem `accessToken` para preencher o cabeçalho Bearer.

O [authGuard](https://github.com/Safforcks/web-agenda/blob/main/src/app/guards/auth.guard.ts) confere a estrutura do token e o claim `exp` antes de liberar a navegação. A validação criptográfica da assinatura ocorre no servidor da API de tarefas.

O logout do front-end remove a sessão local. Não é enviada uma requisição de logout a esta API.

Há uma diferença no contrato de erros consumido pela interface: os componentes de cadastro e login procuram `e.error.mensagem`, enquanto erros de Bean Validation desta API são retornados como um array.

### API de tarefas

A [SecurityConfig](https://github.com/Safforcks/api-tarefas/blob/main/src/main/java/br/com/software/api_tarefas/config/SecurityConfig.java) valida a assinatura e a expiração com JJWT e exige algoritmo `HS256`, além da presença de `sub`, `iat` e `exp`.

A propriedade `jwt.secret` precisa corresponder ao valor utilizado na emissão. Nos arquivos analisados dos dois repositórios, os valores estão alinhados.

Exemplo de consulta autenticada em Bash, usando o token real obtido no login:

```bash
curl -i 'http://localhost:8083/api/v1/tarefas?dataInicio=2026-12-01&dataFim=2026-12-31&pagina=0&tamanho=10' \
  -H 'Authorization: Bearer SEU_TOKEN_JWT'
```

O e-mail presente no `sub` identifica a conta que autenticou. A implementação atual da API de tarefas filtra a consulta pelo período, sem filtrar por esse usuário, e não verifica propriedade nas alterações por UUID. A autenticação do token não representa isolamento de tarefas por conta.

### Executar os três projetos juntos

Com `api-autenticacao`, `api-tarefas` e `web-agenda` em pastas irmãs, a partir da raiz de `api-autenticacao`:

```bash
docker compose up -d --build
docker compose -f ../api-tarefas/docker-compose.yml up -d --build
```

Em outro terminal, na pasta `web-agenda`:

```bash
npm ci
npm start
```

| Componente | Endereço/porta local |
| --- | --- |
| Web Agenda | `http://localhost:4200` |
| Autenticação | `http://localhost:8082` |
| Tarefas | `http://localhost:8083` |
| MySQL da autenticação | `localhost:3307` |
| PostgreSQL de tarefas | `localhost:5435` |

Os requisitos de Node.js e a execução detalhada da interface estão no [README do web-agenda](https://github.com/Safforcks/web-agenda#readme). O banco PostgreSQL e os contratos de tarefas pertencem ao [repositório api-tarefas](https://github.com/Safforcks/api-tarefas).

## Testes automatizados

Os testes estão em [ApiAutenticacaoApplicationTests.java](src/test/java/br/com/software/api_autenticacao/ApiAutenticacaoApplicationTests.java) e utilizam:

- `@SpringBootTest` para carregar a aplicação.
- `@AutoConfigureMockMvc` e `MockMvc` para exercitar os endpoints sem abrir um servidor HTTP real.
- `@ActiveProfiles("test")` para usar H2 em memória.
- JavaFaker com locale `pt-BR` para gerar nomes e e-mails.
- Asserções de status HTTP e de campos das respostas JSON.

| Identificação | Cenário verificado |
| --- | --- |
| TS01 | Criação de usuário com retorno `201` e dados públicos esperados. |
| TS02 | Rejeição de cadastro com e-mail repetido e retorno `409`. |
| TS03 | Rejeição de senha fraca e retorno `400`. |
| TS04 | Autenticação de usuário cadastrado e presença de `accessToken`. |
| TS05 | Rejeição de e-mail/senha inválidos e retorno `401`. |

Executar em Linux/macOS:

```bash
./mvnw test
```

Executar no Windows/PowerShell:

```powershell
.\mvnw.cmd test
```

A suíte utiliza H2 e não precisa de um MySQL local para esses cenários. Os testes não iniciam o Angular nem a API de tarefas, e não verificam o consumo do token pelo outro serviço.

## Documentação Swagger e OpenAPI

A classe [SwaggerConfig.java](src/main/java/br/com/software/api_autenticacao/config/SwaggerConfig.java) define os metadados:

| Metadado | Valor |
| --- | --- |
| Título | `API de Autenticação` |
| Versão da documentação | `1.0.0` |
| Contato | `Rainer Sacks` |

A versão `1.0.0` da documentação é distinta da versão Maven `0.0.1-SNAPSHOT` do artefato.

Com a API em execução, abra o Swagger, selecione a operação, clique em **Try it out**, informe o JSON e execute. Os endpoints de cadastro e login não exigem autorização prévia.

| Recurso | Endereço |
| --- | --- |
| Interface interativa | [http://localhost:8082/swagger-ui/index.html](http://localhost:8082/swagger-ui/index.html) |
| Especificação OpenAPI | [http://localhost:8082/v3/api-docs](http://localhost:8082/v3/api-docs) |

## Consultas administrativas e diagnóstico

### Acessar o MySQL pelo terminal

```bash
docker compose exec mysql mysql -u software -p bd-autenticacao
```

Informe a senha local configurada quando o cliente solicitar.

Para visualizar as tabelas e os mapeamentos criados:

```sql
SHOW TABLES;
DESCRIBE usuarios;
DESCRIBE perfis;
```

Consulta dos usuários com seus perfis, sem selecionar a coluna de senha:

```sql
SELECT
    u.id,
    u.nome,
    u.email,
    p.nome AS perfil
FROM usuarios u
INNER JOIN perfis p ON p.id = u.perfil_id
ORDER BY u.id;
```

### Situações comuns

| Situação | Verificação |
| --- | --- |
| Acessar `localhost:8082/` não mostra o Swagger | Utilize `/swagger-ui/index.html`; a raiz não possui uma página definida. |
| Cadastro retorna `400` | Leia o array de validação e confira nome, e-mail e composição da senha. |
| Cadastro retorna `409` | O e-mail já foi encontrado pelo serviço. |
| Login retorna `401` | O serviço não encontrou a combinação de e-mail e hash de senha. |
| API não conecta ao MySQL na máquina | Confira o banco na porta publicada `3307` e as credenciais. |
| API em contêiner não conecta | Confira a URL injetada com host `mysql` e porta `3306`. |
| Porta ocupada ao iniciar | Verifique processos ou contêineres usando `8082`, `3307` ou `5053`. |
| Navegador bloqueia uma requisição | Confira a origem do front-end e o valor de `cors.enable`. |
| Alterar credenciais no Compose não altera o banco existente | As variáveis de inicialização do MySQL são aplicadas ao preparar um volume novo; confira o usuário já persistido. |
| Token obtido no login é rejeitado na API de tarefas | Confira o valor copiado, a expiração e a correspondência de `jwt.secret` entre os serviços. |
| Erro de validação não aparece corretamente no front-end | A resposta de validação é um array; os componentes atuais procuram uma propriedade `mensagem` no objeto de erro. |

## Telas da integração

Capturas que já acompanhavam o repositório, preservadas abaixo.

### Validação de dados no login

<img width="1920" height="1020" alt="Captura de tela 2026-12-17 235421" src="https://github.com/user-attachments/assets/e5cb137c-098c-4368-af2d-f518bb831c6d" />

### Criação de conta

<img width="1920" height="1020" alt="Captura de tela 2026-12-17 235427" src="https://github.com/user-attachments/assets/7c75692e-51c1-4f93-a6a1-b58cad351b09" />

### Cadastro realizado com sucesso

<img width="1920" height="1020" alt="Captura de tela 2026-12-17 235721" src="https://github.com/user-attachments/assets/733d6855-9f1c-4a8d-be9c-86014c45108e" />


## Fontes e referências

### Código-fonte

As regras e configurações deste documento foram conferidas nos arquivos do projeto:

| Assunto | Fonte |
| --- | --- |
| Rotas e status de sucesso | [UsuarioController.java](src/main/java/br/com/software/api_autenticacao/controllers/UsuarioController.java). |
| Fluxo de negócio, hash e emissão de token | [UsuarioService.java](src/main/java/br/com/software/api_autenticacao/services/UsuarioService.java). |
| Entrada de cadastro e autenticação | [CriarUsuarioRequest.java](src/main/java/br/com/software/api_autenticacao/dtos/CriarUsuarioRequest.java) e [AutenticarUsuarioRequest.java](src/main/java/br/com/software/api_autenticacao/dtos/AutenticarUsuarioRequest.java). |
| Campos das respostas | [CriarUsuarioResponse.java](src/main/java/br/com/software/api_autenticacao/dtos/CriarUsuarioResponse.java) e [AutenticarUsuarioResponse.java](src/main/java/br/com/software/api_autenticacao/dtos/AutenticarUsuarioResponse.java). |
| Mapeamentos do banco | [Usuario.java](src/main/java/br/com/software/api_autenticacao/entities/Usuario.java) e [Perfil.java](src/main/java/br/com/software/api_autenticacao/entities/Perfil.java). |
| Formatos de erro | [GlobalExceptionHandler.java](src/main/java/br/com/software/api_autenticacao/handlers/GlobalExceptionHandler.java) e [exceptions](src/main/java/br/com/software/api_autenticacao/exceptions). |
| Configurações da execução | [application.yaml](src/main/resources/application.yaml), [Dockerfile](Dockerfile) e [docker-compose.yml](docker-compose.yml). |
| Dependências e build | [pom.xml](pom.xml) e [maven-wrapper.properties](.mvn/wrapper/maven-wrapper.properties). |
| Testes e banco em memória | [ApiAutenticacaoApplicationTests.java](src/test/java/br/com/software/api_autenticacao/ApiAutenticacaoApplicationTests.java) e [application-test.yaml](src/main/resources/application-test.yaml). |

### Documentação oficial de apoio

- [Spring Data JPA — métodos de consulta](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html).
- [Spring Boot — inicialização do banco e Hibernate](https://docs.spring.io/spring-boot/how-to/data-initialization.html).
- [Jakarta Bean Validation — especificação](https://jakarta.ee/specifications/bean-validation/3.0/).
- [Java 21 — MessageDigest](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/security/MessageDigest.html).
- [Spring Framework — CORS](https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html).
- [springdoc-openapi — documentação da biblioteca](https://springdoc.org/).
- [Docker Compose — dependências e health checks](https://docs.docker.com/compose/how-tos/startup-order/).
- [MySQL — imagem oficial e inicialização dos volumes](https://hub.docker.com/_/mysql).
- [MySQL 8.4 — comparação de strings e collation](https://dev.mysql.com/doc/refman/8.4/en/case-sensitivity.html).

