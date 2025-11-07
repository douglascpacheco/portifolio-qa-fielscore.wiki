# Casos de Teste  
⚠️ **Legenda de Prioridade**

🔴 Alta  
🟠 Média  
🟡 Baixa  

---

# 📋 Casos de Teste – FielScore  
Baseado na ISO-29119-3.

---

## ✅ 1. AUTENTICAÇÃO (LOGIN)

### CT01 – Realizar login com credenciais válidas 🔴
**Rastreabilidade:** RF-AUTH-01 – Autenticação com usuário válido.  
**Pré-Condições:** Usuário cadastrado; API ativa.  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar POST /auth/login com email e senha válidos | Retornar 200 OK |
| 2 | Validar corpo | Deve retornar token (string JWT) |

**Pós-Condições:** Token válido disponível.

---

### CT02 – Login com credenciais inválidas 🔴  
**Rastreabilidade:** RF-AUTH-02  

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Enviar POST /auth/login com senha errada | Retornar 401 |
| 2 | Validar mensagem | "Credenciais inválidas" |

---

### CT03 – Login com campos obrigatórios ausentes 🟠

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | POST sem email ou senha | 400 Bad Request |
| 2 | Verificar mensagem | Informar campo ausente |

---

### CT04 – Email em formato inválido 🟠

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | POST /auth/login com email inválido | 400 Bad Request |

---

### CT05 – Login com usuário não cadastrado 🟠

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | Login com email inexistente | 401 Unauthorized |

---

---

## ✅ 2. TORCEDORES

### CT06 – Criar torcedor com dados válidos 🔴  
**Pré-Condições:** Email e nr_ft não cadastrados.

| Passo | Ação | Resultado Esperado |
|------|------|---------------------|
| 1 | POST /torcedores com payload válido | 201 Created |
| 2 | Validar corpo | Retorna dados cadastrados |

---

### CT07 – Impedir criação com email duplicado 🔴

| Passo | Ação | Resultado Esperado |
|------|------
