# Projeto API DDD

Este projeto é uma API desenvolvida em .NET utilizando os princípios de Domain-Driven Design (DDD). A arquitetura do projeto está estruturada em diferentes camadas para garantir uma melhor separação de responsabilidades, manutenibilidade e escalabilidade.

## Estrutura do Projeto

O projeto está dividido nas seguintes camadas:

- **API**: Ponto de entrada da aplicação, responsável por receber as requisições HTTP e retornar as respostas.
- **Application**: Contém a lógica de aplicação, coordenando as tarefas e delegando o trabalho para o domínio.
- **Domain**: Contém as regras de negócio e as entidades do domínio.
- **Infrastructure**: Responsável pela comunicação com o banco de dados e outros serviços externos.

## Tecnologias Utilizadas

- .NET 10
- Entity Framework Core
