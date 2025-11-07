# 📋 Casos de Teste - FielScore
Baseado na ISO-29119-3.

⚠️ Legenda Prioridade
- 🔴 Alta
- 🟠 Média
- 🟢 Baixa

---

## 🔹 Módulo Autenticação

### CT01 – Login válido 🔴
**Rastreabilidade:** US01 – Realizar login  
**Pré-Condições:** Usuário cadastrado (torcedor ou admin).  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/auth/login` com email e senha válidos | Retorno 200 e token JWT válido |

**Pós-Condições:** Token JWT armazenado para autenticação nas próximas requisições.

---

### CT02 – Login inválido 🔴
**Rastreabilidade:** US01 – Realizar login  
**Pré-Condições:** Usuário não cadastrado ou senha incorreta.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/auth/login` com email/senha inválidos | Retorno 401 com mensagem de credenciais inválidas |

**Pós-Condições:** Nenhum token gerado.

---

## 🔹 Módulo Torcedores

### CT03 – Criar torcedor válido 🔴
**Rastreabilidade:** US02 – Criar torcedor  
**Pré-Condições:** Nenhum torcedor com mesmo email ou nr_ft.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/torcedores` com dados válidos | Retorno 201 e cadastro criado |

**Pós-Condições:** Torcedor registrado no sistema.

---

### CT04 – Criar torcedor duplicado 🔴
**Rastreabilidade:** US02 – Criar torcedor  
**Pré-Condições:** Torcedor com mesmo email ou nr_ft já existe.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/torcedores` com dados duplicados | Retorno 400 com mensagem de dados duplicados |

**Pós-Condições:** Cadastro não é criado.

---

### CT05 – Listar torcedores como admin 🔴
**Rastreabilidade:** US03 – Listar torcedores  
**Pré-Condições:** Usuário logado como admin, torcedores cadastrados.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/torcedores` com token admin | Retorno 200 e lista de todos os torcedores |

**Pós-Condições:** Lista permanece acessível.

---

### CT06 – Listar torcedores como torcedor 🔴
**Rastreabilidade:** US03 – Listar torcedores  
**Pré-Condições:** Usuário logado como torcedor.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/torcedores` com token torcedor | Retorno 200 com apenas seu próprio cadastro |

**Pós-Condições:** Nenhum outro torcedor listado.

---

### CT07 – Buscar torcedor válido 🟠
**Rastreabilidade:** US04 – Buscar torcedor  
**Pré-Condições:** Torcedor existente cadastrado.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/torcedores/{nr_ft}` com token adequado | Retorno 200 e dados do torcedor |

**Pós-Condições:** Cadastro acessível.

---

### CT08 – Buscar torcedor inexistente 🟠
**Rastreabilidade:** US04 – Buscar torcedor  
**Pré-Condições:** nr_ft não existe.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/torcedores/{nr_ft}` | Retorno 404 com mensagem "Torcedor não encontrado" |

**Pós-Condições:** Nenhum dado retornado.

---

### CT09 – Deletar torcedor como admin 🔴
**Rastreabilidade:** US05 – Deletar torcedor  
**Pré-Condições:** Torcedor cadastrado, usuário logado como admin.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar DELETE em `/torcedores/{nr_ft}` | Retorno 204 e torcedor removido |

**Pós-Condições:** Torcedor removido do sistema.

---

### CT10 – Deletar torcedor inexistente 🔴
**Rastreabilidade:** US05 – Deletar torcedor  
**Pré-Condições:** Torcedor não existe, usuário admin.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar DELETE em `/torcedores/{nr_ft}` | Retorno 404 com mensagem "Torcedor não encontrado" |

**Pós-Condições:** Nenhuma alteração no sistema.

---

## 🔹 Módulo Jogos

### CT11 – Criar jogo válido 🔴
**Rastreabilidade:** US06 – Criar jogo  
**Pré-Condições:** Usuário logado como admin.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/jogos` com dados válidos | Retorno 201 e jogo criado |

**Pós-Condições:** Jogo disponível no sistema.

---

### CT12 – Criar jogo duplicado 🔴
**Rastreabilidade:** US06 – Criar jogo  
**Pré-Condições:** Jogo com mesma data, categoria e adversário já cadastrado.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/jogos` com dados duplicados | Retorno 409 com mensagem "Jogo já cadastrado" |

**Pós-Condições:** Nenhuma alteração no sistema.

---

### CT13 – Criar jogo com data inválida 🔴
**Rastreabilidade:** US06 – Criar jogo  
**Pré-Condições:** Data do jogo >30 dias anterior.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/jogos` | Retorno 400 com mensagem de data inválida |

**Pós-Condições:** Jogo não criado.

---

### CT14 – Listar todos os jogos 🟠
**Rastreabilidade:** US07 – Listar jogos  
**Pré-Condições:** Jogos cadastrados.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/jogos` | Retorno 200 e lista de jogos |

**Pós-Condições:** Lista acessível.

---

### CT15 – Listar jogos com filtro 🟠
**Rastreabilidade:** US07 – Listar jogos  
**Pré-Condições:** Jogos cadastrados.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/jogos?data=YYYY-MM-DD&competicao=XYZ` | Retorno 200 com jogos filtrados |

**Pós-Condições:** Lista filtrada exibida.

---

### CT16 – Atualizar jogo válido 🔴
**Rastreabilidade:** US08 – Atualizar jogo  
**Pré-Condições:** Usuário admin e jogo existente.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar PUT em `/jogos/{id}` com novos dados | Retorno 200 e jogo atualizado |

**Pós-Condições:** Dados do jogo atualizados.

---

### CT17 – Atualizar jogo inexistente 🔴
**Rastreabilidade:** US08 – Atualizar jogo  
**Pré-Condições:** Jogo não existe.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar PUT em `/jogos/{id}` | Retorno 404 com mensagem "Jogo não encontrado" |

**Pós-Condições:** Nenhuma alteração.

---

### CT18 – Atualizar jogo duplicado 🔴
**Rastreabilidade:** US08 – Atualizar jogo  
**Pré-Condições:** Jogo com mesma data e adversário já existe.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar PUT em `/jogos/{id}` | Retorno 409 com mensagem "Jogo já cadastrado" |

**Pós-Condições:** Nenhuma alteração.

---

### CT19 – Deletar jogo válido 🔴
**Rastreabilidade:** US09 – Deletar jogo  
**Pré-Condições:** Jogo existente e usuário admin.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar DELETE em `/jogos/{id}` | Retorno 204 e jogo removido |

**Pós-Condições:** Jogo deletado do sistema.

---

### CT20 – Deletar jogo inexistente 🔴
**Rastreabilidade:** US09 – Deletar jogo  
**Pré-Condições:** Jogo não existe.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar DELETE em `/jogos/{id}` | Retorno 404 com mensagem "Jogo não encontrado" |

**Pós-Condições:** Nenhuma alteração.

---

## 🔹 Módulo Frequências (Presenças)

### CT21 – Registrar presença válida 🔴
**Rastreabilidade:** US10 – Registrar presença  
**Pré-Condições:** Torcedor logado, jogo existente, ausência de presença prévia.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/frequencias` com id_jogo, nr_ft, tipo_ingresso e valor_pago | Retorno 201 e frequência registrada com pontuação correta |

**Pós-Condições:** Presença registrada no sistema.

---

### CT22 – Registrar presença duplicada 🔴
**Rastreabilidade:** US10 – Registrar presença  
**Pré-Condições:** Presença já registrada para o mesmo torcedor e jogo.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/frequencias` | Retorno 409 com mensagem "Presença já registrada" |

**Pós-Condições:** Nenhuma alteração.

---

### CT23 – Registrar presença com data inválida 🔴
**Rastreabilidade:** US10 – Registrar presença  
**Pré-Condições:** Data do jogo >30 dias anterior.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar POST em `/frequencias` | Retorno 400 com mensagem de data inválida |

**Pós-Condições:** Nenhum registro criado.

---

### CT24 – Listar frequências como admin 🟠
**Rastreabilidade:** US11 – Listar frequências  
**Pré-Condições:** Usuário admin logado.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/frequencias?torcedorId={id}&includeStats=true` | Retorno 200 com todas as frequências e estatísticas |

**Pós-Condições:** Lista de frequências completa acessível.

---

### CT25 – Listar frequências como torcedor 🟠
**Rastreabilidade:** US11 – Listar frequências  
**Pré-Condições:** Torcedor logado.  
**Passos:**

| Passo | Ação | Resultado Esperado |
|-------|------|------------------|
| 1 | Enviar GET em `/frequencias?torcedorId={id}&includeStats=true` | Retorno 200 com apenas suas próprias frequências e estatísticas |

**Pós-Condições:** Frequências do torcedor acessíveis.

