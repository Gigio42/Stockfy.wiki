# Estrutura do Projeto

```plaintext
main/
├── Server/
│   ├── logger.js
│   ├── server.js
│   └── API/
│       ├── Controllers/
│       │   ├── admController.js
│       │   ├── ComprasController.js
│       │   ├── PCPController.js
│       │   ├── producaoController.js
│       │   └── RecebimentoController.js
│       ├── Models/
│       │   ├── chapasModel.js
│       │   ├── chapa_itemModel.js
│       │   ├── conjugacoesModel.js
│       │   ├── itemModel.js
│       │   ├── item_maquinaModel.js
│       │   ├── maquinaModel.js
│       │   └── usuariosModel.js
│       ├── Routes/
│       │   ├── ADMRoute.js
│       │   ├── comprasRoute.js
│       │   ├── index.js
│       │   ├── PCPRoute.js
│       │   ├── producaoRoute.js
│       │   └── recebimentoRoute.js
│       └── validators/
│           ├── admValidator.js
│           ├── compraValidators.js
│           ├── pcpValidator.js
│           └── recebimentoValidators.js
├── Client/
│   ├── adm/
│   │   ├── admnew.css
│   │   ├── admnew.html
│   │   └── admnew.js
│   ├── compras/
│   │   ├── adicionar_manualmente.js
│   │   ├── compras.css
│   │   ├── compras.html
│   │   ├── fernandez.js
│   │   └── penha-irani.js
│   ├── historico/
│   │   ├── historico.css
│   │   ├── historico.html
│   │   └── historico.js
│   ├── login/
│   │   ├── login.css
│   │   ├── login.html
│   │   └── login.js
│   ├── PCP/
│   │   ├── pcp.css
│   │   ├── pcp.html
│   │   ├── pcp.js
│   │   ├── scripts/
│   │   │   ├── consulta/
│   │   │   │   ├── ChapaCard.js
│   │   │   │   ├── ItemCard.js
│   │   │   │   └── mainConsulta.js
│   │   │   ├── reserva/
│   │   │   │   ├── card.js
│   │   │   │   └── mainForm.js
│   │   │   ├── utils/
│   │   │   │   ├── connection.js
│   │   │   │   ├── dom.js
│   │   │   │   └── modalUtil.js
│   ├── produção/
│   │   ├── producao.css
│   │   ├── producao.html
│   │   └── producao.js
│   │   └── scripts/
│   │       ├── cardCreator.js
│   │       ├── connections.js
│   │       ├── render.js
│   │       └── userInfo.js
│   └── recebimento/
│       ├── atualizar.js
│       ├── file-info.js
│       ├── recebimento.css
│       ├── recebimento.html
│       └── style.css
