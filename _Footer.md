# 🧾 Casos de Teste Padronizados — Endpoints `/torcedores` e `/auth/login`

## 🔐 POST /auth/login

| Nº | Método | Cenário | Status Esperado | Tipo de Teste |
|----|---------|----------|----------------|----------------|
| 1 | **POST** | Deve retornar 200 ao autenticar com credenciais válidas (retornando token em formato string) | 200 (OK) | ✅ Positivo |
| 2 | **POST** | Deve retornar 401 ao tentar autenticar com credenciais inválidas | 401 (Unauthorized) | ❌ Negativo |

---

## 👥 /torcedores

| Nº | Método | Cenário | Status Esperado | Tipo de Teste |
|----|---------|----------|----------------|----------------|
| 3 | **POST** | Deve retornar 201 ao criar o cadastro de torcedor com sucesso | 201 (Created) | ✅ Positivo |
| 4 | **POST** | Deve retornar 201 ao criar o cadastro de administrador com sucesso | 201 (Created) | ✅ Positivo |
| 5 | **POST** | Deve retornar 400 ao tentar criar um cadastro com perfil (*role*) inválido | 400 (Bad Request) | ❌ Negativo |
| 6 | **POST** | Deve retornar 409 ao tentar criar um cadastro já existente | 409 (Conflict) | ❌ Negativo |
| 7 | **GET** | Deve retornar 200 ao listar apenas o próprio cadastro (perfil torcedor) | 200 (OK) | ✅ Positivo |
| 8 | **GET** | Deve retornar 200 ao buscar o próprio cadastro pelo ID (perfil torcedor) | 200 (OK) | ✅ Positivo |
| 9 | **GET** | Deve retornar 403 ao tentar acessar o cadastro de outro torcedor | 403 (Forbidden) | ❌ Negativo |
| 10 | **GET** | Deve retornar 200 ao listar todos os cadastros (perfil admin) | 200 (OK) | ✅ Positivo |
| 11 | **GET** | Deve retornar 200 ao buscar qualquer torcedor pelo ID (perfil admin) | 200 (OK) | ✅ Positivo |
| 12 | **DELETE** | Deve retornar 204 ao excluir um torcedor com sucesso (perfil admin) | 204 (No Content) | ✅ Positivo |
| 13 | **DELETE** | Deve retornar 404 ao tentar excluir um torcedor inexistente (perfil admin) | 404 (Not Found) | ❌ Negativo |
| 14 | **DELETE** | Deve retornar 403 ao tentar excluir um usuário sem permissão (perfil torcedor) | 403 (Forbidden) | ❌ Negativo |
