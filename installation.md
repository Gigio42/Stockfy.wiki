### Instalação

#### Clone o Repositório

Execute o commando para pegar o repo na main:

```bash
git clone https://github.com/Gigio42/PiSegundoSem.git
```

#### Instale as Dependências

Instalar as dependências do package-json:

```bash
npm install
```

#### Configuração do Banco de Dados

Em seguida, se for necessário, (caso o banco de dados já esteja pronto e configurado na main):

```bash
npm run prisma
```

Este comando irá executar as migrações do Prisma para criar e atualizar o banco de dados conforme necessário. Depois irá iniciar o servidor com o Nodemon.

#### Inicie o Servidor

Por fim, se precisar apenas iniciar o servidor sem atualizar o banco:

```bash
npm start
```

O servidor será iniciado e estará pronto para uso em [http://localhost:3000](http://localhost:3000).
