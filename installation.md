### Instalação

#### Clone o Repositório

Execute o seguinte comando para clonar o repositório principal:

```bash
git clone https://github.com/Gigio42/PiSegundoSem.git
```

#### Instale as Dependências

Instale as dependências do arquivo package.json:

```bash
npm install
```

#### Configuração do Banco de Dados

Antes de iniciar o servidor, certifique-se de definir a variável de ambiente `DATABASE_URL` apontando para o arquivo do banco de dados SQLite. Se necessário, você pode configurá-lo como:

```bash
export DATABASE_URL="file:../Server/estoque.sqlite"
```

Em seguida, execute o seguinte comando para criar e atualizar o banco de dados, se necessário:

```bash
npm run prisma
```

Este comando executará as migrações do Prisma para criar e atualizar o banco de dados conforme necessário. Em seguida, iniciará o servidor usando o Nodemon.

#### Inicie o Servidor

Após configurar o banco de dados e iniciar o servidor, você pode iniciar o servidor executando o seguinte comando:
em ambientes windows:
```bash
npm start
```
em ambientes Linux:
```bash
npm start
```

O servidor será iniciado e estará pronto para uso em [http://localhost:3000](http://localhost:3000).

Lembre-se de que, após iniciar o servidor, se precisar executar as páginas do cliente, é necessário hospedar temporariamente as páginas estáticas em uma porta diferente da 3000, como o `serve` ou `five server`.
