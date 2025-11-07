# ⚽ Fiel Score - Casos de Teste

Baseado na ISO-29119-3.

---
# Casos de Teste  
⚠️ **Legenda de Prioridade**

🔴 Alta  
🟠 Média  
🟡 Baixa 

---

###  AUTENTICAÇÃO — login.test.js

### CT01 – Deve retornar 200 ao autenticar com credenciais válidas 🔴  
**Rastreabilidade:** RF-AUTH-01  
**Pré-condição:** Usuário cadastrado com email e senha válidos.

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `POST /auth/login` com email e senha válidos | 200 OK |
| 2 | Validar corpo | Deve retornar token JWT válido |

---

### CT02 – Deve retornar 401 ao tentar autenticar com credenciais inválidas 🔴  
**Rastreabilidade:** RF-AUTH-02  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar `POST /auth/login` com senha incorreta | 401 Unauthorized |
| 2 | Validar mensagem | "Credenciais inválidas" |

---

### CT03 – Deve retornar 404 ao tentar autenticar com usuário não cadastrado 🔴  
**Rastreabilidade:** RF-AUTH-03  
**Pré-condição:** Usuário **não cadastrado** no sistema.  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `POST /auth/login` com email inexistente | 404 Not Found |
| 2 | Validar mensagem | "Usuário não encontrado" |


---

## TORCEDORES — torcedores.test.js

### CT04 – Deve retornar 201 ao criar o cadastro do torcedor com sucesso 🔴  
**Rastreabilidade:** RF-TOR-01  
**Pré-condição:** Email e nr_ft não cadastrados.  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `POST /torcedores` com payload válido (perfil torcedor) | 201 Created |
| 2 | Validar corpo | Deve retornar dados cadastrados do torcedor |

---

### CT05 – Deve retornar 201 ao criar o cadastro do administrador com sucesso 🔴  
**Rastreabilidade:** RF-TOR-02  
**Pré-condição:** Email e nr_ft não cadastrados.  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `POST /torcedores` com payload válido (perfil admin) | 201 Created |
| 2 | Validar corpo | Deve retornar dados cadastrados do admin |

---

### CT06 – Deve retornar 400 ao tentar criar um cadastro com perfil (role) inválido 🟠  
**Rastreabilidade:** RN-TOR-01  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `POST /torcedores` com role inválido | 400 Bad Request |
| 2 | Validar mensagem | "Perfil inválido" |

---

### CT07 – Deve retornar 409 ao tentar criar um cadastro já existente 🔴  
**Rastreabilidade:** RN-TOR-02  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `POST /torcedores` com email ou nr_ft já existente | 409 Conflict |
| 2 | Validar mensagem | "Torcedor já cadastrado" |

---

### CT08 – Retornar 200 apenas com dados do torcedor autenticado (perfil torcedor) 🔴  
**Rastreabilidade:** RF-TOR-03  
**Pré-condição:** Token de torcedor comum.  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `GET /torcedores` com token torcedor | 200 OK |
| 2 | Validar corpo | Retorna apenas os dados do próprio torcedor |

---

### CT09 – Deve retornar 200 ao buscar o próprio cadastro pelo ID (perfil torcedor) 🔴  
**Rastreabilidade:** RF-TOR-04  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `GET /torcedores/{id}` com ID próprio | 200 OK |
| 2 | Validar corpo | Retorna dados do próprio torcedor |

---

### CT10 – Deve retornar 403 ao tentar acessar o cadastro de outro torcedor 🔴  
**Rastreabilidade:** RN-TOR-03  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `GET /torcedores/{id}` com ID de outro torcedor | 403 Forbidden |
| 2 | Validar mensagem | "Acesso não autorizado" |

---

### CT11 – Deve retornar 200 ao listar todos os cadastros (perfil admin) 🔴  
**Rastreabilidade:** RF-TOR-05  
**Pré-condição:** Token admin.  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `GET /torcedores` com token admin | 200 OK |
| 2 | Validar corpo | Retorna todos os cadastros |

---

### CT12 – Deve retornar 200 ao buscar qualquer torcedor pelo ID (perfil admin) 🔴  
**Rastreabilidade:** RF-TOR-06  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `GET /torcedores/{id}` com token admin | 200 OK |
| 2 | Validar corpo | Retorna dados do torcedor solicitado |

---

### CT13 – Deve retornar 204 ao excluir um torcedor com sucesso (perfil admin) 🔴  
**Rastreabilidade:** RF-TOR-07  
**Pré-condição:** Torcedor existente.  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `DELETE /torcedores/{id}` com token admin | 204 No Content |
| 2 | Validar resposta | Torcedor removido |

---

### CT14 – Deve retornar 404 ao tentar excluir um torcedor inexistente (perfil admin) 🟠  
**Rastreabilidade:** RN-TOR-04  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `DELETE /torcedores/{id}` inexistente | 404 Not Found |
| 2 | Validar mensagem | "Torcedor não encontrado" |

---

### CT15 – Deve retornar 403 ao tentar excluir um usuário sem permissão (perfil torcedor) 🔴  
**Rastreabilidade:** RN-TOR-05  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar `DELETE /torcedores/{id}` com token torcedor | 403 Forbidden |
| 2 | Validar mensagem | "Acesso não autorizado" |

## JOGOS — jogos.test.js

### CT16 – Deve retornar 201 ao cadastrar um jogo com sucesso 🔴  
**Rastreabilidade:** RF-JOG-01  
**Pré-condição:** Jogo ainda não cadastrado; token admin válido.

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `POST /jogos` com payload válido | 201 Created |
| 2 | Validar corpo | Retorna dados cadastrados do jogo |

---

### CT17 – Deve retornar 409 ao tentar criar um jogo já cadastrado 🔴  
**Rastreabilidade:** RN-JOG-01

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `POST /jogos` com dados de jogo existente | 409 Conflict |
| 2 | Validar mensagem | "Jogo já cadastrado" |

---

### CT18 – Deve retornar 403 ao tentar cadastrar um jogo sem permissão (perfil torcedor) 🔴  
**Rastreabilidade:** RF-JOG-02  
**Pré-condição:** Token de torcedor.

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `POST /jogos` com token torcedor | 403 Forbidden |
| 2 | Validar mensagem | "Acesso não autorizado" |

---

### CT19 – Deve retornar 400 ao tentar cadastrar um jogo com campos inválidos/incompletos 🟠  
**Rastreabilidade:** RN-JOG-02

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `POST /jogos` com campos obrigatórios faltando | 400 Bad Request |
| 2 | Validar mensagem | Indica os campos ausentes ou inválidos |

---

### CT20 – Deve retornar 200 ao listar todos os jogos 🟠  
**Rastreabilidade:** RF-JOG-03

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `GET /jogos` | 200 OK |
| 2 | Validar corpo | Retorna array de jogos cadastrados |

---

### CT21 – Deve retornar 200 ao buscar um jogo pelo ID existente 🟠  
**Rastreabilidade:** RF-JOG-04

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `GET /jogos/:id` válido | 200 OK |
| 2 | Validar corpo | Retorna os dados do jogo correto |

---

### CT22 – Deve retornar 404 ao tentar buscar um jogo inexistente pelo campo competição 🟠 
**Rastreabilidade:** RN-JOG-03

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `GET /jogos?competicao=valorInexistente` | 404 Not Found |
| 2 | Validar mensagem | "Jogo não encontrado" |

---

### CT23 – Deve retornar 200 ao atualizar um jogo com sucesso (perfil admin) 🔴  
**Rastreabilidade:** RF-JOG-05  
**Pré-condição:** Token admin válido; jogo existente.

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `PUT /jogos/:id` com payload válido | 200 OK |
| 2 | Validar corpo | Dados do jogo atualizados |

---

### CT24 – Deve retornar 403 ao tentar atualizar um jogo sem permissão (perfil torcedor) 🔴  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `PUT /jogos/:id` com token torcedor | 403 Forbidden |
| 2 | Validar mensagem | "Acesso não autorizado" |

---

### CT25 – Deve retornar 404 ao tentar atualizar ou buscar um jogo inexistente 🟠  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `PUT /jogos/:id` inexistente | 404 Not Found |
| 2 | Validar mensagem | "Jogo não encontrado" |

---

### CT26 – Deve retornar 400 ao tentar atualizar um jogo com dados inválidos 🟠  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `PUT /jogos/:id` com payload inválido | 400 Bad Request |
| 2 | Validar mensagem | Indica campos inválidos ou ausentes |

---

### CT27 – Deve retornar 204 ao excluir um jogo com sucesso (perfil admin) 🔴  
**Rastreabilidade:** RF-JOG-06  
**Pré-condição:** Token admin válido; jogo existente.

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `DELETE /jogos/:id` | 204 No Content |
| 2 | Validar ausência | Jogo removido do sistema |

---

### CT28 – Deve retornar 404 ao tentar excluir um jogo inexistente 🟠   

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `DELETE /jogos/:id` inexistente | 404 Not Found |
| 2 | Validar mensagem | "Jogo não encontrado" |

---

### CT29 – Deve retornar 403 ao tentar excluir um jogo sem permissão (perfil torcedor) 🔴  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | `DELETE /jogos/:id` com token torcedor | 403 Forbidden |
| 2 | Validar mensagem | "Acesso não autorizado" |

---

### FREQUÊNCIA — frequencia.test.js

### CT30 – Deve retornar 201 ao registrar frequência do próprio torcedor 🔴  
**Endpoint:** `POST /frequencia`  
**Pré-condição:** Token do torcedor válido.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar `POST /frequencia` com token do próprio torcedor | 201 Created |
| 2 | Validar corpo | Registro criado corretamente |

---

### CT31 – Deve retornar 403 ao tentar registrar frequência de outro torcedor sem ser admin 🔴  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST com token de torcedor para outro nr-ft | 403 Forbidden |
| 2 | Validar mensagem | "Acesso não autorizado" |

---

### CT32 – Deve retornar 201 ao registrar frequência para qualquer torcedor com perfil admin 🔴  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST com token admin e outro torcedor | 201 Created |
| 2 | Validar corpo | Registro criado corretamente |

---

### CT33 – Deve retornar 409 ao tentar registrar presença duplicada 🔴  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST repetindo torcedor + jogo | 409 Conflict |
| 2 | Validar mensagem | "Presença já registrada" |

---

### CT34 – Deve retornar 201 e pontuação correta ao registrar ingresso tipo "FT" 🟠  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST com `tipo_ingresso = "FT"` | 201 Created |
| 2 | Validar pontuação | Deve retornar 20 pontos |

---

### CT35 – Deve retornar 201 e pontuação correta ao registrar ingresso tipo "meia" 🟡  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST com `tipo_ingresso = "meia"` | 201 Created |
| 2 | Validar pontuação | Deve retornar 10 pontos |

---

### CT36 – Deve retornar 201 e pontuação correta ao registrar ingresso tipo "inteira" 🟠  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST com `tipo_ingresso = "inteira"` | 201 Created |
| 2 | Validar pontuação | Deve retornar 15 pontos |

---

### CT37 – Deve retornar 404 ao registrar frequência para nr-ft inexistente 🔴  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST com nr-ft inexistente | 404 Not Found |
| 2 | Validar mensagem | "Torcedor não encontrado" |

---

### CT38 – Deve retornar 404 ao registrar frequência para jogo inexistente 🔴  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST com id_jogo inexistente | 404 Not Found |
| 2 | Validar mensagem | "Jogo não encontrado" |

---

### CT39 – Deve retornar 400 ao tentar registrar frequência com campos obrigatórios ausentes 🟠  
**Endpoint:** `POST /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST sem algum campo obrigatório | 400 Bad Request |
| 2 | Validar mensagem | Deve indicar qual campo está faltando |

---

### CT40 – Deve retornar 200 e listar todas as frequências (perfil admin) 🟠   
**Endpoint:** `GET /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET com token admin | 200 OK |
| 2 | Validar corpo | Retorna lista completa de frequências |

---

### CT41 – Deve retornar 200 e listar apenas as próprias frequências (perfil torcedor) 🟠   
**Endpoint:** `GET /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET com token do torcedor | 200 OK |
| 2 | Validar corpo | Retorna apenas frequências do torcedor autenticado |

---

### CT42 – Deve retornar 200 e exibir as estatísticas de fidelidade quando `includeStats=true` 🟡  
**Endpoint:** `GET /frequencia?includeStats=true`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET com `includeStats=true` | 200 OK |
| 2 | Validar corpo | Retorna frequências + estatísticas de fidelidade |

---

### CT43 – Deve retornar 200 e listar apenas as frequências quando `includeStats=false` 🟡 
**Endpoint:** `GET /frequencia?includeStats=false`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET com `includeStats=false` | 200 OK |
| 2 | Validar corpo | Retorna apenas frequências sem estatísticas |

---

### CT44 – Deve retornar 400 ao enviar parâmetro `includeStats` inválido 🟠  
**Endpoint:** `GET /frequencia?includeStats=abc`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET com `includeStats` inválido | 400 Bad Request |
| 2 | Validar mensagem | Deve indicar valor inválido |

---

### CT45 – Deve retornar 403 ao tentar visualizar frequências de outro torcedor (perfil torcedor) 🔴  
**Endpoint:** `GET /frequencia?torcedorId=...`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET com token torcedor tentando acessar outro torcedor | 403 Forbidden |
| 2 | Validar mensagem | "Acesso não autorizado" |

---

### CT46 – Deve retornar 404 ao consultar frequências de torcedor inexistente 🔴  
**Endpoint:** `GET /frequencia?torcedorId=...`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET com nr-ft inexistente | 404 Not Found |
| 2 | Validar mensagem | "Torcedor não encontrado" |

---

### CT47 – Deve retornar 400 ao não informar o parâmetro `torcedorId` 🟠  
**Endpoint:** `GET /frequencia`  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET sem `torcedorId` | 400 Bad Request |
| 2 | Validar mensagem | "Parâmetro torcedorId obrigatório"


