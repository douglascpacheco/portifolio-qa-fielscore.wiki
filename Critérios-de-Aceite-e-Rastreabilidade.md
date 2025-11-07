# ⚽ Fiel Score – Critérios de Aceite e Rastreabilidade
---

## ⚫ ÉPICO 01 – Autenticação

| US | Descrição | Prioridade | Critérios de Aceite |
|----|-----------|------------|-------------------|
| **US01** | Realizar login (torcedor ou admin) | 🔴 Alta | • CA01.1 – Usuário deve conseguir realizar login usando email e senha válidos.<br>• CA01.2 – Login inválido retorna erro 401.<br>• CA01.3 – Login bem-sucedido retorna token JWT válido. |

---

## ⚫ ÉPICO 02 – Torcedores

| US | Descrição | Prioridade | Critérios de Aceite |
|----|-----------|------------|-------------------|
| **US02** | Criar torcedor | 🔴 Alta | • CA02.1 – Torcedor só pode criar seu próprio cadastro.<br>• CA02.2 – Email e nr_ft devem ser únicos.<br>• CA02.3 – Dados inválidos retornam 400.<br>• CA02.4 – Cadastro bem-sucedido retorna 201. |
| **US03** | Listar torcedores | 🔴 Alta | • CA03.1 – Admin lista todos os torcedores.<br>• CA03.2 – Torcedor comum vê apenas seu próprio cadastro.<br>• CA03.3 – Acesso negado retorna 403. |
| **US04** | Buscar torcedor por nr_ft | 🟠 Média | • CA04.1 – Retorna torcedor correspondente ao nr_ft.<br>• CA04.2 – Torcedor só acessa seus dados; admin acessa qualquer torcedor.<br>• CA04.3 – Torcedor não encontrado retorna 404.<br>• CA04.4 – Acesso negado retorna 403. |
| **US05** | Deletar torcedor | 🔴 Alta | • CA05.1 – Apenas admin pode deletar torcedores.<br>• CA05.2 – Torcedor inexistente retorna 404.<br>• CA05.3 – Exclusão bem-sucedida retorna 204. |

---

## ⚫ ÉPICO 03 – Jogos

| US | Descrição | Prioridade | Critérios de Aceite |
|----|-----------|------------|-------------------|
| **US06** | Criar jogo | 🔴 Alta | • CA06.1 – Apenas admin pode criar.<br>• CA06.2 – Campos obrigatórios preenchidos.<br>• CA06.3 – Jogo duplicado retorna 409.<br>• CA06.4 – Criação bem-sucedida retorna 201. |
| **US07** | Listar jogos | 🟠 Média | • CA07.1 – Qualquer usuário pode listar.<br>• CA07.2 – Filtros retornam resultados corretos.<br>• CA07.3 – Status 200 e array de jogos. |
| **US08** | Atualizar jogo | 🔴 Alta | • CA08.1 – Apenas admin.<br>• CA08.2 – Jogo inexistente retorna 404.<br>• CA08.3 – Atualização bem-sucedida retorna 200.<br>• CA08.4 – Conflito de jogo existente retorna 409. |
| **US09** | Deletar jogo | 🔴 Alta | • CA09.1 – Apenas admin.<br>• CA09.2 – Jogo inexistente retorna 404.<br>• CA09.3 – Exclusão bem-sucedida retorna 204. |

---

## ⚫ ÉPICO 04 – Frequências (Presenças)

| US | Descrição | Prioridade | Critérios de Aceite |
|----|-----------|------------|-------------------|
| **US10** | Registrar presença | 🔴 Alta | • CA10.1 – Torcedor só registra para si; admin para qualquer torcedor.<br>• CA10.2 – Presença duplicada retorna 409.<br>• CA10.3 – Registro bem-sucedido retorna 201 com pontuação:<br>  • Tipo "FT" → 20 pontos<br>  • Tipo "Inteira" → 15 pontos<br>  • Tipo "Meia" → 10 pontos |
| **US11** | Listar frequências e estatísticas | 🟠 Média | • CA11.1 – Admin visualiza todas.<br>• CA11.2 – Torcedor só suas próprias.<br>• CA11.3 – Inclui total de jogos, pontuação e nível de fidelidade.<br>• CA11.4 – Níveis:<br>  • Fazendinha ≤30<br>  • Pacaembu 31–60<br>  • Itaquera >60 |


## ⚠️ Legenda de Prioridade

- 🔴 **Alta** – Funcionalidade crítica para o funcionamento do sistema.  
- 🟠 **Média** – Importante, mas não impede execução parcial do sistema.  
- 🟡 **Baixa** – Pode ser entregue posteriormente sem impacto imediato.
