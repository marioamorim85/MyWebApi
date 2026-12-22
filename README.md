# MyWebApi · Gestão de estudantes com ASP.NET Core

Exemplo de API em **.NET 8** com persistência em SQL Server. O ponto de partida é a ligação entre a configuração da aplicação e as operações sobre estudantes.

## Ler o código

- [Program.cs](MyWebApi/Program.cs) configura o acesso a SQL Server e a documentação Swagger.
- [StudentService.cs](MyWebApi/Services/StudentService.cs) recebe o contexto por injeção de dependências. Compara a consulta por identificador com a atualização e a eliminação de um registo.

## Compilar

Com o SDK do .NET 8, na raiz:

```sh
dotnet build MyWebApi/MyWebApi.csproj
```

Para executar a API, configura `ConnectionStrings__DefaultConnection` no ambiente local e prepara uma base SQL Server de teste com o esquema esperado. Mantém as credenciais fora do Git. Usa apenas registos fictícios.

**Exercício** — Observa a diferença entre procurar um identificador inexistente e passá-lo a `DeleteStudent`. Onde deve ser feita a tradução de uma exceção do serviço para uma resposta HTTP?
