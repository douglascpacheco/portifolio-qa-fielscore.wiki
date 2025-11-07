# 📑 Critérios de Aceite e Rastreabilidade - FielScore

---

## 🟣 ÉPICO 01 – Autenticação

| US | Descrição | Prioridade | Critérios de Aceite | Casos de Teste |
|----|-----------|------------|-------------------|----------------|
| **US01** | Realizar login (torcedor ou admin) | 🔴 Alta | • CA01.1 – Usuário deve conseguir realizar login usando email e senha válidos.<br>• CA01.2 – Login inválido retorna erro 401.<br>• CA01.3 – Login bem-sucedido retorna token JWT válido. | CT01 – Login válido 🔴<br>CT02 – Login inválido 🔴 |

---

## 🟣 ÉPICO 02 – Torcedores

| US | Descrição | Prioridade | Critérios de Aceite | Casos de Teste |
|----|-----------|------------|-------------------|----------------|
| **US02** | Criar torcedor | 🔴 Alta | • CA02.1 – Torcedor só pode criar seu próprio cadastro.<br>• CA02.2 – Email e nr_ft devem ser únicos.<br>• CA02.3 – Dados inválidos ou duplicados retornam 400.<br>• CA02.4 – Cadastro bem-sucedido retorna 201. | CT03 – Criar torcedor válido 🔴<br>CT04 – Criar torcedor com dados duplicados 🔴 |
| **US03** | Listar torcedores | 🔴 Alta | • CA03.1 – Admin lista todos os torcedores.<br>• CA03.2 – Torcedor comum vê apenas seu próprio cadastro.<br>• CA03.3 – Acesso negado retorna 403. | CT05 – Listar torcedores como admin 🔴<br>CT06 – Listar torcedores como torcedor 🔴 |
| **US04** | Buscar torcedor por nr_ft | 🟠 Média | • CA04.1 – Retorna torcedor correspondente ao nr_ft.<br>• CA04.2 – Torcedor só acessa seus dados; admin acessa qualquer torcedor.<br>• CA04.3 – Torcedor não encontrado retorna 404.<br>• CA04.4 – Acesso negado retorna 403. | CT07 – Buscar torcedor válido 🟠<br>CT08 – Buscar torcedor inexistente 🟠 |
| **US05** | Deletar torcedor | 🔴 Alta | • CA05.1 – Apenas admin pode deletar torcedores.<br>• CA05.2 – Torcedor inexistente retorna 404.<br>• CA05.3 – Exclusão bem-sucedida retorna 204. | CT09 – Deletar torcedor como admin 🔴<br>CT10 – Deletar torcedor inexistente 🔴 |

---

## 🟣 ÉPICO 03 – Jogos

| US | Descrição | Prioridade | Critérios de Aceite | Casos de Teste |
|----|-----------|------------|-------------------|----------------|
| **US06** | Criar jogo | 🔴 Alta | • CA06.1 – Apenas admin pode criar.<br>• CA06.2 – Campos obrigatórios preenchidos.<br>• CA06.3 – Data não pode ser >30 dias anterior (erro 400).<br>• CA06.4 – Jogo duplicado retorna 409.<br>• CA06.5 – Criação bem-sucedida retorna 201. | CT11 – Criar jogo válido 🔴<br>CT12 – Criar jogo duplicado 🔴<br>CT13 – Criar jogo com data inválida 🔴 |
| **US07** | Listar jogos | 🟠 Média | • CA07.1 – Qualquer usuário pode listar.<br>• CA07.2 – Filtros retornam resultados corretos.<br>• CA07.3 – Status 200 e array de jogos. | CT14 – Listar todos os jogos 🟠<br>CT15 – Listar jogos com filtro 🟠 |
| **US08** | Atualizar jogo | 🔴 Alta | • CA08.1 – Apenas admin.<br>• CA08.2 – Jogo inexistente retorna 404.<br>• CA08.3 – Atualização bem-sucedida retorna 200.<br>• CA08.4 – Conflito de jogo existente retorna 409. | CT16 – Atualizar jogo válido 🔴<br>CT17 – Atualizar jogo inexistente 🔴<br>CT18 – Atualizar jogo duplicado 🔴 |
| **US09** | Deletar jogo | 🔴 Alta | • CA09.1 – Apenas admin.<br>• CA09.2 – Jogo inexistente retorna 404.<br>• CA09.3 – Exclusão bem-sucedida retorna 204. | CT19 – Deletar jogo válido 🔴<br>CT20 – Deletar jogo inexistente 🔴 |

---

## 🟣 ÉPICO 04 – Frequências (Presenças)

| US | Descrição | Prioridade | Critérios de Aceite | Casos de Teste |
|----|-----------|------------|-------------------|----------------|
| **US10** | Registrar presença | 🔴 Alta | • CA10.1 – Torcedor só registra para si; admin para qualquer torcedor.<br>• CA10.2 – Presença duplicada retorna 409.<br>• CA10.3 – Data do jogo >30 dias retorna 400.<br>• CA10.4 – Registro bem-sucedido retorna 201 com pontuação:<br>  • Tipo "FT" → 20 pontos<br>  • Tipo "Inteira" → 15 pontos<br>  • Tipo "Meia" → 10 pontos | CT21 – Registrar presença válida 🔴<br>CT22 – Registrar presença duplicada 🔴<br>CT23 – Registrar presença com data inválida 🔴 |
| **US11** | Listar frequências e estatísticas | 🟠 Média | • CA11.1 – Admin visualiza todas.<br>• CA11.2 – Torcedor só suas próprias.<br>• CA11.3 – Inclui total de jogos, pontuação e nível de fidelidade.<br>• CA11.4 – Níveis:<br>  • Fazendinha ≤30<br>  • Pacaembu 31–60<br>  • Itaquera >60 | CT24 – Listar frequências como admin 🟠<br>CT25 – Listar frequências como torcedor 🟠 |

---

> ✅ Observação: Os CT (Casos de Teste) devem ser detalhados no padrão ISO-29119-3, conforme já estruturado anteriormente, com **Passos, Pré-Condições e Pós-Condições**.

