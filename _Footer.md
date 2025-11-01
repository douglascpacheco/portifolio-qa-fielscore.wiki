# 🧾 Casos de Teste Padronizados — Endpoint `/torcedores`

| Nº | Método | Cenário | Status Esperado |
|----|---------|----------|----------------|
| 1 | **POST** | Deve retornar 201 ao criar o cadastro de torcedor com sucesso | 201 (Created) |
| 2 | **POST** | Deve retornar 201 ao criar o cadastro de administrador com sucesso | 201 (Created) |
| 3 | **POST** | Deve retornar 400 ao tentar criar um cadastro com perfil (*role*) inválido | 400 (Bad Request) |
| 4 | **POST** | Deve retornar 409 ao tentar criar um cadastro já existente | 409 (Conflict) |
| 5 | **GET** | Deve retornar 200 ao listar apenas o próprio cadastro (perfil torcedor) | 200 (OK) |
| 6 | **GET** | Deve retornar 200 ao buscar o próprio cadastro pelo ID (perfil torcedor) | 200 (OK) |
| 7 | **GET** | Deve retornar 403 ao tentar acessar o cadastro de outro torcedor | 403 (Forbidden) |
| 8 | **GET** | Deve retornar 200 ao listar todos os cadastros (perfil admin) | 200 (OK) |
| 9 | **GET** | Deve retornar 200 ao buscar qualquer torcedor pelo ID (perfil admin) | 200 (OK) |
| 10 | **DELETE** | Deve retornar 204 ao excluir um torcedor com sucesso (perfil admin) | 204 (No Content) |
| 11 | **DELETE** | Deve retornar 404 ao tentar excluir um torcedor inexistente (perfil admin) | 404 (Not Found) |
| 12 | **DELETE** | Deve retornar 403 ao tentar excluir um usuário sem permissão (perfil torcedor) | 403 (Forbidden) |
