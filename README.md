# API_REST_web3_CP3029433

Este repositório contém três microserviços Node.js usando Express e Sequelize com MySQL:

- `cliente-service` – gerencia clientes
- `pedido-service` – gerencia pedidos e consulta clientes/produtos
- `produto-service` – gerencia produtos

Cada serviço roda isoladamente em sua própria porta e banco de dados.

## Pré-requisitos

- Node.js 18+ instalado
- MySQL rodando localmente (ou ajustar variáveis de ambiente)

## Configuração inicial

1. Navegue até cada pasta (`cliente-service`, `pedido-service`, `produto-service`) e execute:
   ```sh
   npm install
   ```
2. Crie os bancos de dados no MySQL:
   ```sql
   CREATE DATABASE cliente_db;
   CREATE DATABASE pedido_db;
   CREATE DATABASE produto_db;
   ```
3. Ajuste as credenciais em `.env` de cada serviço se necessário.

## Como executar

Abra três terminais distintos e, para cada serviço, rode:

```sh
cd cliente-service
npm start
```
```sh
cd pedido-service
npm start
```
```sh
cd produto-service
npm start
```

Os serviços iniciam sincronizando o modelo com o banco (altera/gera tabelas).

## Endpoints principais

### cliente-service (porta 3001)
- `POST /clientes` – criar cliente
- `GET /clientes` – listar
- `GET /clientes/:id` – obter cliente
- `PUT /clientes/:id` – atualizar
- `DELETE /clientes/:id` – apagar

### produto-service (porta 3003)
- `POST /produtos` – criar produto
- `GET /produtos` – listar todos
- `GET /produtos/:id` – obter produto
- `PUT /produtos/:id` – atualizar
- `DELETE /produtos/:id` – apagar

### pedido-service (porta 3002)
- `POST /pedidos` – criar pedido (body inclui `clienteId` e lista `produtos` de ids)
- `GET /pedidos` – listar
- `GET /pedidos/:id` – obter
- `PUT /pedidos/:id` – atualizar (valida cliente/produtos)
- `DELETE /pedidos/:id` – apagar

> O serviço de pedidos valida via HTTP que o `clienteId` existe em `cliente-service` e cada id de produto existe em `produto-service`.

## Observações

- Você pode testar usando Postman, curl ou similar.
- Para limpar os dados, apague as tabelas direto no banco ou rode `sequelize.sync({ force: true })` no código.
- Este README foi escrito por mim durante o desenvolvimento do projeto.
