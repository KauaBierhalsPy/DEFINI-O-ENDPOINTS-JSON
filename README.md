{
  "produtos": {
    "GET /produtos": {
      "descricao": "Lista todos os produtos disponíveis",
      "metodo": "GET",
      "resposta": [
        {
          "id": 1,
          "nome": "Mouse Gamer",
          "descricao": "Mouse com LED RGB",
          "preco": 129.90
        }
      ]
    },
    "POST /produtos": {
      "descricao": "Cadastra um novo produto",
      "metodo": "POST",
      "corpo": {
        "nome": "Teclado Mecânico",
        "descricao": "Teclado com switches azuis",
        "preco": 199.90
      }
    },
    "PUT /produtos/{id}": {
      "descricao": "Atualiza os dados de um produto existente",
      "metodo": "PUT",
      "corpo": {
        "nome": "Teclado RGB",
        "descricao": "Teclado com iluminação personalizável",
        "preco": 219.90
      }
    },
    "DELETE /produtos/{id}": {
      "descricao": "Remove um produto pelo ID",
      "metodo": "DELETE"
    }
  },
  "clientes": {
    "GET /clientes": {
      "descricao": "Lista todos os clientes cadastrados",
      "metodo": "GET",
      "resposta": [
        {
          "id": 1,
          "nome": "João Silva",
          "email": "joao@email.com"
        }
      ]
    },
    "POST /clientes": {
      "descricao": "Cadastra um novo cliente",
      "metodo": "POST",
      "corpo": {
        "nome": "Maria Oliveira",
        "email": "maria@email.com"
      }
    }
  },
  "pedidos": {
    "POST /pedidos": {
      "descricao": "Cria um novo pedido com itens",
      "metodo": "POST",
      "corpo": {
        "cliente_id": 1,
        "itens": [
          {
            "produto_id": 2,
            "quantidade": 1
          },
          {
            "produto_id": 5,
            "quantidade": 3
          }
        ]
      }
    },
    "GET /pedidos?cliente_id={id}": {
      "descricao": "Lista os pedidos de um cliente específico",
      "metodo": "GET",
      "resposta": [
        {
          "pedido_id": 10,
          "data_pedido": "2025-11-08 14:30:00",
          "itens": [
            {
              "produto": "Mouse Gamer",
              "quantidade": 1
            },
            {
              "produto": "Teclado RGB",
              "quantidade": 2
            }
          ]
        }
      ]
    }
  }
}
