## Scripts

### Migrate

Este script executa o comando `prisma migrate dev`, que é usado para aplicar migrações ao banco de dados. Ele permite que você versione e gerencie as alterações do esquema do banco de dados.

```bash
"migrate": "prisma migrate dev",
```

### Generate

Este script executa o comando `prisma generate`, que é usado para gerar o cliente Prisma. O cliente Prisma fornece acesso ao banco de dados e é usado para interagir com ele a partir do seu código.

```bash
"generate": "prisma generate",
```

### Start

Este script inicia o servidor usando o Nodemon. Ele monitora os arquivos no diretório do servidor e reinicia automaticamente o servidor sempre que detecta uma alteração nos arquivos.

```bash
"start": "nodemon .\\Server\\server.js",
```

### StartUnix

Este script é semelhante ao script "Start", mas é projetado para sistemas operacionais baseados em Unix, como Linux e macOS.

```bash
"startUnix": "nodemon ./Server/server.js",
```

### Prisma

Este script é uma combinação de vários outros scripts. Ele executa os scripts "Migrate", "Generate" e "Start" em sequência.

```bash
"prisma": "npm run migrate && npm run generate && npm run start",
```

### Chapatest

Este script executa o arquivo `gerar_chapas.cjs` localizado no diretório `Test/generators`. Ele é usado para inserir chapas no banco de dados automaticamente.

```bash
"chapatest": "node ./Test/generators/gerar_chapas.cjs",
```

### Start-and-test

Este script é usado em um workflow específico. Ele executa migrações, gera o cliente Prisma, inicia o servidor e executa o script "Chapatest".

```bash
"start-and-test": "prisma migrate dev --name auto_migration && npm run generate && start-server-and-test startUnix http://localhost:3000 chapatest",
```

### Studio

Este script inicia o Prisma Studio, uma ferramenta visual para explorar e gerenciar o banco de dados.

```bash
"studio": "npx prisma studio --port 2943"
```
