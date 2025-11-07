# Casos de Teste
⚠️ Legenda Prioridade

🔴 Alta  
🟠 Média  
🟢 Baixa

---

# 📋 Casos de Teste – FielScore

Baseado na ISO-29119-3.

---

## ✅ 1. AUTENTICAÇÃO (LOGIN)

### CT01 – Realizar login com credenciais válidas 🔴
**Rastreabilidade:** RF-AUTH-01 – Autenticação com usuário válido.  
**Pré-Condições:** Usuário cadastrado; API ativa.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST /auth/login com email e senha válidos | Retornar 200 OK |
| 2 | Validar corpo | Deve retornar token (string JWT) |

**Pós-Condições:** Token válido disponível.

---

### CT02 – Login com credenciais inválidas 🔴
**Rastreabilidade:** RF-AUTH-02  
**Pré-Condições:** API ativa.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST /auth/login com senha errada | Retornar 401 |
| 2 | Validar mensagem | Credenciais inválidas. |

---

### CT03 – Login com campos obrigatórios ausentes 🟠
**Rastreabilidade:** RN Campos obrigatórios.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST /auth/login sem email ou senha | Retornar 400 |
| 2 | Verificar mensagem | Informar campo ausente |

---

### CT04 – Email em formato inválido 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST /auth/login com email inválido | Retornar 400 |

---

### CT05 – Login com usuário não cadastrado 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Login com email inexistente | Retornar 401 |

---

## ✅ 2. TORCEDORES

### CT06 – Criar torcedor com dados válidos 🔴
**Rastreabilidade:** RF-TOR-01 – Cadastro de torcedor.  
**Pré-Condições:** Email e nr_ft não cadastrados.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST /torcedores com payload válido | Retornar 201 Created |
| 2 | Validar corpo | Deve retornar dados cadastrados |

---

### CT07 – Impedir criação de torcedor com email duplicado 🔴
**Rastreabilidade:** RN – email único.  
**Pré-Condições:** Email já cadastrado.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST /torcedores com email já existente | Retornar 409 Conflict |

---

### CT08 – Impedir criação com nr_ft duplicado 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST /torcedores com nr_ft repet_
