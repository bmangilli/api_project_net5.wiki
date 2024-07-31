## Endpoints da API

### Clientes

#### GET /api/clientes
**Descrição**: Retorna uma lista de todos os clientes.
- **Resposta de Sucesso**:
  - **Código**: 200 OK
  - **Conteúdo**: Lista de clientes

#### GET /api/clientes/{id}
**Descrição**: Retorna um cliente pelo ID.
- **Parâmetros**:
  - **id** (int): ID do cliente
- **Resposta de Sucesso**:
  - **Código**: 200 OK
  - **Conteúdo**: Detalhes do cliente
- **Resposta de Erro**:
  - **Código**: 404 Not Found
  - **Conteúdo**: Cliente não encontrado

#### POST /api/clientes
**Descrição**: Cria um novo cliente.
- **Corpo da Requisição**:
  - **Exemplo**:
    ```json
    {
      "nome": "Nome do Cliente",
      "cnpj": "12345678901234",
      "endereco": "Endereço do Cliente",
      "telefone": "1234567890123"
    }
    ```
- **Resposta de Sucesso**:
  - **Código**: 201 Created
  - **Conteúdo**: Cliente criado
- **Resposta de Erro**:
  - **Código**: 400 Bad Request
  - **Conteúdo**: Mensagem de erro

#### PUT /api/clientes/{id}
**Descrição**: Atualiza um cliente pelo ID.
- **Parâmetros**:
  - **id** (int): ID do cliente
- **Corpo da Requisição**:
  - **Exemplo**:
    ```json
    {
      "id": 1,
      "nome": "Nome Atualizado",
      "cnpj": "12345678901234",
      "endereco": "Endereço Atualizado",
      "telefone": "1234567890123"
    }
    ```
- **Resposta de Sucesso**:
  - **Código**: 204 No Content
- **Resposta de Erro**:
  - **Código**: 400 Bad Request
  - **Conteúdo**: Mensagem de erro
  - **Código**: 404 Not Found
  - **Conteúdo**: Cliente não encontrado

#### DELETE /api/clientes/{id}
**Descrição**: Exclui um cliente pelo ID.
- **Parâmetros**:
  - **id** (int): ID do cliente
- **Resposta de Sucesso**:
  - **Código**: 204 No Content
- **Resposta de Erro**:
  - **Código**: 404 Not Found
  - **Conteúdo**: Cliente não encontrado