# 🧪 Tabela de Casos de Teste — Endpoint `/torcedores`

| Nº | Método | Cenário | Status Esperado | Tipo de Teste |
|----|---------|----------|-----------------|----------------|
| 1 | **POST** | Deve retornar **201** ao criar o cadastro do torcedor com sucesso | 201 (Created) | ✅ Positivo |
| 2 | **POST** | Deve retornar **201** ao criar o cadastro do administrador com sucesso | 201 (Created) | ✅ Positivo |
| 3 | **POST** | Deve retornar **400** ao criar o cadastro com perfil (*role*) diferente de Torcedor ou Admin | 400 (Bad Request) | ❌ Negativo |
| 4 | **POST** | Deve retornar **409** ao tentar criar um cadastro duplicado | 409 (Conflict) | ❌ Negativo |
| 5 | **GET** | Perfil **Torcedor**, deve listar apenas o seu cadastro | 200 (OK) | ✅ Positivo |
| 6 | **GET** | Torcedor deve buscar com sucesso seu cadastro passando seu ID de identificação | 200 (OK) | ✅ Positivo |
| 7 | **GET** | Torcedor não pode buscar o cadastro de outro torcedor | 403 (Forbidden) | ❌ Negativo |
| 8 | **GET** | Perfil **Admin**, deve listar todos os usuários cadastrados com sucesso | 200 (OK) | ✅ Positivo |
| 9 | **GET** | **Admin** pode buscar qualquer torcedor passando seu ID de identificação | 200 (OK) | ✅ Positivo |
| 10 | **DELETE** | Perfil **Admin** deve excluir um torcedor com sucesso | 204 (No Content) | ✅ Positivo |
| 11 | **DELETE** | Deve retornar **404** ao tentar excluir um usuário inexistente | 404 (Not Found) | ❌ Negativo |
| 12 | **DELETE** | Deve retornar **403** ao perfil de Torcedor ao tentar excluir um usuário | 403 (Forbidden) | ❌ Negativo |
