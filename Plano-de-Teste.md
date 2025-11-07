# ⚽ Fiel Score — Plano e Estratégia de Testes Adaptada
**Baseado na ISO-29119-3**

---

## 1. Épico e Estimativa Geral de Esforço em Testes
**Épico:** Gestão completa do FielScore — autenticação, cadastro de torcedores, registro de presenças, estatísticas de fidelidade e gerenciamento de jogos.  
**Capacidade da Sprint (15 dias)**: 120h

🎯 **Critérios de Priorização**:
* Impacto no Negócio (Alta / Média / Baixa)  
* Probabilidade de Ocorrência do Defeito (Alta / Média / Baixa)  
* Criticidade Técnica / Segurança (Alta / Média / Baixa)

## Estimativa Geral de Esforço

| Atividade | Esforço (h) | Observação |
|-----------|------------|------------|
| 📝 Planejamento Testes | 10h | Revisão de casos existentes, definição de cenários, alinhamento de prioridades |
| 🖱️ Testes Funcionais Manuais | 40h | Execução de casos de teste detalhados: login, torcedores, jogos, frequências |
| 🔍 Testes Exploratórios | 15h | Explorar fluxos não cobertos, validar exceções e erros inesperados |
| ⚙️ Testes Não-Funcionais | 8h | Performance básica, carga simples, validação de limites e tempos de resposta |
| 🤖 Automação | 20h | Scripts de teste automatizado para login, torcedores, jogos e frequências |
| 🐞 Reporte e registro de defeitos | 5h | Documentação, gravação de evidências, criação de bugs no sistema de rastreio |
| 🤝 Apoio ao time, refinamento, análise de defeitos, regressivo | 22h | Participação em daily, reuniões de refinamento, testes regressivos em correções |

**Total:** 120h

---

## 2. Estimativa de Esforço em Testes

### 2.1 Por Épico
Épico | Descrição | ⏱️ Esforço (h)
---|---|---
Autenticação | Login válido e inválido, token JWT | 6
Torcedores | Cadastro, listagem, busca, exclusão, permissões | 10
Jogos | Criação, listagem, atualização, exclusão, duplicidade | 10
Frequência | Registro de presença, duplicidade, pontuação | 8
Estatísticas | Visualização de fidelidade, includeStats | 6

➡️ Total: 40h  

---

## 3. Condições de Teste e Camadas

### Código da US: US001 – Autenticação do torcedor
| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT01 | Autenticar com email e senha válidos | Retornar 200 OK e token JWT | API |
| CT02 | Autenticar com senha inválida | Retornar 401 Unauthorized e mensagem "Credenciais inválidas" | API |
| CT03 | Autenticar com usuário não cadastrado | Retornar 404 Not Found e mensagem "Usuário não encontrado" | API |

### Código da US: US002 – Cadastro de torcedores e administradores
| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT04 | Criar torcedor com dados válidos | Retornar 201 Created e dados cadastrados | API |
| CT05 | Criar administrador com dados válidos | Retornar 201 Created e dados cadastrados | API |
| CT06 | Criar cadastro com perfil inválido | Retornar 400 Bad Request e mensagem de erro | API |
| CT07 | Criar cadastro já existente | Retornar 409 Conflict e mensagem "Torcedor já cadastrado" | API |
| CT08 | Listar apenas dados do torcedor autenticado | Retornar 200 OK e apenas os dados do próprio torcedor | API |
| CT09 | Buscar próprio cadastro pelo ID | Retornar 200 OK com dados corretos | API |
| CT10 | Tentar acessar outro torcedor (perfil torcedor) | Retornar 403 Forbidden | API |
| CT11 | Listar todos cadastros (perfil admin) | Retornar 200 OK com todos os cadastros | API |
| CT12 | Buscar torcedor pelo ID (perfil admin) | Retornar 200 OK com dados corretos | API |
| CT13 | Excluir torcedor com perfil admin | Retornar 204 No Content | API |
| CT14 | Excluir torcedor inexistente | Retornar 404 Not Found | API |
| CT15 | Excluir sem permissão (perfil torcedor) | Retornar 403 Forbidden | API |

### Código da US: US003 – Gestão de jogos
| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT16 | Criar jogo com dados válidos (admin) | Retornar 201 Created | API |
| CT17 | Criar jogo já existente | Retornar 409 Conflict | API |
| CT18 | Criar jogo sem permissão (torcedor) | Retornar 403 Forbidden | API |
| CT19 | Criar jogo com campos inválidos/incompletos | Retornar 400 Bad Request | API |
| CT20 | Listar todos jogos | Retornar 200 OK com array de jogos | API |
| CT21 | Buscar jogo existente pelo ID | Retornar 200 OK com dados corretos | API |
| CT22 | Buscar jogo inexistente | Retornar 404 Not Found | API |
| CT23 | Atualizar jogo existente (admin) | Retornar 200 OK e dados atualizados | API |
| CT24 | Atualizar jogo sem permissão (torcedor) | Retornar 403 Forbidden | API |
| CT25 | Atualizar jogo inexistente | Retornar 404 Not Found | API |
| CT26 | Atualizar jogo com dados inválidos | Retornar 400 Bad Request | API |
| CT27 | Excluir jogo existente (admin) | Retornar 204 No Content | API |
| CT28 | Excluir jogo inexistente | Retornar 404 Not Found | API |
| CT29 | Excluir sem permissão (torcedor) | Retornar 403 Forbidden | API |

### Código da US: US004 – Registro de presença e pontuação
| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT30 | Registrar frequência do próprio torcedor | 201 Created e dados da presença | API |
| CT31 | Registrar frequência de outro torcedor sem permissão | 403 Forbidden | API |
| CT32 | Registrar frequência para qualquer torcedor (admin) | 201 Created | API |
| CT33 | Registrar presença duplicada | 409 Conflict e mensagem "Presença já registrada" | API |
| CT34 | Registrar ingresso tipo FT | 201 Created e pontuação 20 | API |
| CT35 | Registrar ingresso tipo meia | 201 Created e pontuação 10 | API |
| CT36 | Registrar ingresso tipo inteira | 201 Created e pontuação 15 | API |
| CT37 | Registrar frequência para nr-ft inexistente | 404 Not Found e mensagem "Torcedor não encontrado" | API |
| CT38 | Registrar frequência para jogo inexistente | 404 Not Found e mensagem "Jogo não encontrado" | API |
| CT39 | Registrar frequência com campos obrigatórios ausentes | 400 Bad Request | API |

### Código da US: US005 – Visualização de frequências e estatísticas
| ID   | Condição | Resultado Esperado | Camada |
|------|----------|------------------|--------|
| CT40 | Listar todas frequências (admin) | 200 OK com array completo | API |
| CT41 | Listar próprias frequências (torcedor) | 200 OK com dados próprios | API |
| CT42 | Exibir estatísticas de fidelidade (includeStats=true) | 200 OK com stats | API |
| CT43 | Listar frequências sem estatísticas (includeStats=false) | 200 OK apenas com registros | API |
| CT44 | Enviar parâmetro includeStats inválido | 400 Bad Request | API |
| CT45 | Tentar visualizar frequências de outro torcedor | 403 Forbidden | API |
| CT46 | Consultar frequências de torcedor inexistente | 404 Not Found | API |
| CT47 | Não informar parâmetro torcedorId | 400 Bad Request | API |

---

## 4. Missões de Teste Exploratório
- Missão 1: Testar fluxos completos de torcedor → login → registro de presença → visualização de estatísticas.
- Missão 2: Explorar cenários de erro e limites, como duplicidade, campos inválidos e permissão insuficiente.
- Missão 3: Verificar respostas de endpoints sem token ou com token inválido.

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|-------|------------------|
| Performance | Tempo de resposta dos endpoints principais | < 500ms |
| Carga | Executar múltiplos registros simultâneos | Sistema não falhar e manter integridade |
| Segurança | Acesso sem token JWT | 401 Unauthorized |
| Segurança | Acesso com token de perfil inadequado | 403 Forbidden |

---

## 6. Riscos e Mitigações
| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Banco em memória não persistente | Alto | Recriar dados antes de cada teste, usar fixtures JSON |
| Erros de autenticação | Médio | Validar token JWT e testes de acesso restrito |
| Dados duplicados em testes | Médio | Limpar arrays e usar dados únicos por teste |
| Dependência de ambiente local | Médio | Garantir versão Node.js consistente e .env configurado |
