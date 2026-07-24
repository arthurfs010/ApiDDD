# ApiDDD

Este é um projeto de API em C# desenvolvido utilizando os princípios da arquitetura **Domain-Driven Design (DDD)** e **.NET 10**. O objetivo deste projeto é demonstrar uma estrutura escalável, de fácil manutenção e com clara separação de responsabilidades.

## Arquitetura

O projeto está dividido nas seguintes camadas:

- **ApiDDD.API:** Camada de apresentação que contém os controladores da API, configurações do Swagger e injeção de dependência.
- **ApiDDD.Application:** Camada de aplicação responsável por orquestrar os casos de uso, utilizando DTOs e mapeamento (AutoMapper) para se comunicar com o domínio.
- **ApiDDD.Domain:** Camada central do projeto que contém as entidades do domínio, interfaces de repositórios e serviços. Não possui dependências com outras camadas.
- **ApiDDD.Infrastructure:** Camada de infraestrutura responsável pela persistência de dados (Entity Framework Core, PostgreSQL) e configurações de injeção de dependência (Autofac).

## Tecnologias e Pacotes

- .NET 10
- Entity Framework Core
- PostgreSQL (Npgsql)
- AutoMapper
- Autofac (Injeção de Dependência)
- Swagger (Swashbuckle)
- OData

## Como Executar

1. Certifique-se de ter o [.NET 10 SDK](https://dotnet.microsoft.com/) instalado.
2. Clone o repositório.
3. Restaure os pacotes NuGet: `dotnet restore`
4. Execute o projeto API: `dotnet run --project ApiDDD.API`
