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
| 1 | POST /torcedores com nr_ft repetido | 409 Conflict |

---

### CT09 – Campo obrigatório ausente no cadastro 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST sem um dos campos obrigatórios | 400 Bad Request |

---

### CT10 – Listar apenas o próprio cadastro quando perfil torcedor 🔴
**Rastreabilidade:** RN – Restrição por perfil.  
**Pré-Condições:** Token de torcedor comum.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | GET /torcedores com token torcedor | Retornar somente seus dados |

---

### CT11 – Listar todos os torcedores (admin) 🔴
**Pré-Condições:** Token admin.  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | GET /torcedores | Listar todos os cadastros |

---

### CT12 – Buscar torcedor por ID (admin ou dono) 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | GET /torcedores/{id} | Retornar dados do torcedor |

---

### CT13 – Impedir acesso a dados de outro torcedor (perfil torcedor) 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | GET /torcedores/{id} com ID de outro torcedor | 403 Forbidden |

---

### CT14 – Deletar torcedor (somente admin) 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | DELETE /torcedores/{id} com token admin | 200 OK |
| 2 | Validar corpo | Torcedor removido com sucesso. |

---

### CT15 – Impedir deletar torcedor sem permissão 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | DELETE /torcedores/{id} com token torcedor | 403 Forbidden |

---

## ✅ 3. JOGOS

### CT16 – Criar jogo (somente admin) 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST /jogos com token admin | 201 |

---

### CT17 – Impedir criação de jogo duplicado 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST jogo com mesmo nome/data | 409 – Jogo já cadastrado. |

---

### CT18 – Listar jogos (acesso público) 🟢

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | GET /jogos sem token | 200 e lista de jogos |

---

### CT19 – Atualizar jogo (admin) 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | PUT /jogos/{id} | 200 OK |

---

### CT20 – Impedir atualização sem permissão 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | PUT com token de torcedor | 403 Forbidden |

---

### CT21 – Deletar jogo (admin) 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | DELETE /jogos/{id} | 200 OK |

---

## ✅ 4. PRESENÇAS

### CT22 – Registrar presença válida (torcedor ou admin) 🔴
**Rastreabilidade:** RF-PRE-01  

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST /presencas com id_torcedor e id_jogo válidos | 201 Created |
| 2 | Validar pontuação | Deve retornar pontos conforme regra de negócio |

---

### CT23 – Impedir presença duplicada no mesmo jogo 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST segunda presença para o mesmo torcedor/jogo | 409 – Presença já registrada |

---

### CT24 – Torcedor só pode registrar para si 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST presença com id_torcedor diferente do token | 403 Forbidden |

---

### CT25 – Admin pode registrar para qualquer torcedor 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | POST presença com token admin e outro torcedor | 201 Created |

---

## ✅ 5. FREQUÊNCIAS / ESTATÍSTICAS

### CT26 – Listar frequências de todos os torcedores (admin) 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | GET /frequencias com token admin | Retornar lista completa |

---

### CT27 – Listar somente suas frequências (torcedor) 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | GET /frequencias com token torcedor | Retornar apenas suas presenças |

---

### CT28 – Calcular corretamente pontuação de FT 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Registrar presença com tipo_ingresso = "FT" | Pontos esperados: 20 |

---

### CT29 – Calcular pontuação de inteira 🟠

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | tipo_ingresso = "inteira" | Pontos esperados: 15 |

---

### CT30 – Calcular pontuação de meia 🟢

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | tipo_ingresso = "meia" | Pontos esperados: 10 |

---

### CT31 – Exibir categoria de fidelidade correta 🔴

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Consultar /frequencias | Exibir categoria conforme pontuação total:<br>• Até 30 → Fazendinha<br>• 31–60 → Pacaembu<br>• >60 → Itaquera |