🔐 Onze API — Autenticação

API REST desenvolvida com Java e Spring Boot, voltada para autenticação e gerenciamento de usuários.

O projeto tem como objetivo fornecer uma estrutura de autenticação para aplicações, utilizando persistência de dados com MySQL e recursos de segurança baseados em JWT.

🚀 Tecnologias utilizadas
Java 25
Spring Boot 4.1.2
Spring Web MVC — construção de APIs REST.
Spring Data JPA — persistência e comunicação com o banco de dados.
Spring Validation — validação de dados.
MySQL 8.4 — banco de dados relacional.
JWT — autenticação baseada em tokens.
Springdoc OpenAPI — documentação da API.
Lombok — redução de código boilerplate.
Docker Compose — gerenciamento dos serviços.
Maven — gerenciamento de dependências e build.
📁 Estrutura do projeto
text
onze-api-autenticacao/
├── .mvn/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
├── docker-compose.yml
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md

⚙️ Pré-requisitos

Antes de executar o projeto, tenha instalado:

Java 25 ou superior.
Docker e Docker Compose.
Git.
🛠️ Instalação e execução
1. Clone o repositório
bash
git clone https://github.com/Flipviduani/onze-api-autenticacao.git

2. Acesse a pasta
bash
cd onze-api-autenticacao

3. Inicie os serviços do banco de dados
bash
docker compose up -d


O Docker Compose disponibiliza:

Serviço	Porta
MySQL	3307
phpMyAdmin	5053
4. Execute a aplicação

Linux/macOS:

bash
./mvnw spring-boot:run


Windows:

bash
mvnw.cmd spring-boot:run

🗄️ Banco de dados

O projeto utiliza MySQL como banco de dados relacional.

O ambiente Docker Compose configura:

Banco: bd-autenticacao
Usuário: vidu
Porta externa: 3307

O phpMyAdmin pode ser acessado em:

text
http://localhost:5053


Atenção: as credenciais configuradas no Docker Compose são destinadas ao ambiente de desenvolvimento. Utilize variáveis de ambiente e credenciais seguras em produção.

🔑 Autenticação

O projeto possui dependência JWT para implementar autenticação baseada em tokens.

O fluxo conceitual de autenticação envolve:

Recebimento das credenciais do usuário.
Validação das informações.
Autenticação do usuário.
Geração de um token JWT.
Utilização do token para acessar recursos protegidos.
📚 Documentação da API

O projeto possui dependência Springdoc OpenAPI para disponibilizar documentação interativa dos endpoints.

A rota de acesso à interface Swagger deve ser confirmada na configuração da aplicação.

🐳 Docker

Para iniciar os serviços:

bash
docker compose up -d


Para verificar os containers:

bash
docker compose ps


Para interromper os serviços:

bash
docker compose down


Para interromper e remover também os volumes:

bash
docker compose down -v

👨‍💻 Autor

Flipviduani

GitHub: @Flipviduani

Desenvolvido com Java e Spring Boot. 🚀
