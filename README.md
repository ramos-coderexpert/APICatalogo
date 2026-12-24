# APICatalogo

API REST para gerenciar um catálogo de produtos e categorias, com cadastro e login de usuários.

É um projeto de estudo, feito com .NET 8 a partir do conteúdo do [Macoratti](https://macoratti.net), para praticar recursos comuns em APIs ASP.NET Core.

## O que pratiquei

- **Autenticação:** ASP.NET Core Identity e token JWT, exigido em todas as rotas de produtos e categorias
- **Acesso a dados:** EF Core com SQL Server, Repository e Unit of Work, com `AsNoTracking` nas leituras
- **Paginação e filtros:** até 50 itens por página, com filtro de produtos por preço e de categorias por nome
- **Limite de requisições:** 3 a cada 10 segundos na maioria das rotas de categorias, com resposta `429` ao exceder
- **Organização:** DTOs com AutoMapper, filtro de log e tratamento global de erros
- **Documentação e testes:** Swagger e primeiros testes com xUnit e FluentAssertions

## Como rodar

O projeto está configurado para Windows. Você precisa do [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), do SQL Server Express (instância `localhost\SQLEXPRESS`) e da ferramenta `dotnet-ef`:

```bash
dotnet tool install --global dotnet-ef
```

Depois, clone, crie o banco e inicie a API:

```bash
git clone https://github.com/ramos-coderexpert/APICatalogo.git
cd APICatalogo
dotnet ef database update --project APICatalogo
dotnet run --project APICatalogo --launch-profile https
```

As migrations já inserem categorias e produtos de exemplo. Se o seu SQL Server usa outra instância, altere `DefaultConnection` em `APICatalogo/appsettings.json`.

## Como usar

1. Abra `https://localhost:7095/swagger`.
2. Crie um usuário em `POST /api/Autoriza`. A resposta já traz o token.
3. Clique em **Authorize** e informe `Bearer` seguido de um espaço e do token.

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/Autoriza` | Cadastra um usuário e devolve o token |
| POST | `/api/Autoriza/login` | Faz login e devolve o token |
| GET | `/Produtos` | Lista produtos com paginação |
| GET | `/Produtos/menorPreco` | Lista produtos por preço |
| GET | `/Produtos/filter/preco/pagination` | Filtra produtos por preço |
| GET | `/Categorias` | Lista categorias com paginação |
| GET | `/Categorias/categoriasProdutos` | Lista categorias com seus produtos |
| GET | `/Categorias/filter/preco/pagination` | Filtra categorias por nome |

Produtos e categorias também têm busca por `id`, criação, alteração e exclusão (`GET`, `POST`, `PUT` e `DELETE`).

Exemplo de paginação: `/Produtos?PageNumber=1&PageSize=10`

## Testes

O projeto `ApiCatalogoxUnitTests` testa o controller de categorias. Os testes ainda dependem do banco local e alteram seus dados, e alguns precisam de ajuste para passar.
