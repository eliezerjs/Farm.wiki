Repositório do código fonte de desafio técnico.

Considerações:

* Entity Framework - Utilizado code First para criação da base de dados local.

Passo a passo da microsoft para execução da migration:

1 - Enable-Migrations: Enables the migration in your project by creating a Configuration class.
2 - Add-Migration: Creates a new migration class as per specified name with the Up() and Down() methods.
3 - Update-Database: Executes the last migration file created by the Add-Migration command and applies changes to the database schema.

Execute o seguinte comando:

Add-Migration "Initial"
Update-Database

A base de dados foi disponibilizada no path do projeto.("database"), o arquivo Avaliacao.Mdf pode ser copiado para o path do seu usuário e a aplicação vai rodar sem necessidade de intervenção da migration existente.

Ao realizar a execução do projeto a seguinte tela será apresentada:

![image](https://user-images.githubusercontent.com/72146356/174168640-181029fb-bc49-4a0a-969e-c881733e984b.png)
