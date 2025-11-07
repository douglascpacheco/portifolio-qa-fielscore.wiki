# 📋 Plano de Teste - FielScore

## 1. Identificação do Projeto
- **Nome do Projeto:** FielScore
- **Descrição:** Sistema de controle de frequência de torcedores nos jogos do Corinthians, com cadastro de torcedores, registro de presenças, estatísticas de fidelidade e autenticação JWT.
- **Versão do Sistema:** 1.0.0
- **Data:** 06/11/2025
- **Responsável pelo QA:** [Nome do QA]

---

## 2. Objetivos do Teste
- Garantir que todas as funcionalidades do FielScore funcionem conforme requisitos funcionais e regras de negócio.
- Validar a integridade dos endpoints da API.
- Assegurar que o sistema trate corretamente erros, duplicidades e regras de acesso (torcedor/admin).
- Gerar evidências e relatórios de qualidade para tomada de decisão da gerência técnica.

---

## 3. Escopo do Teste

### 3.1 Funcionalidades a serem testadas
- **Autenticação:**
  - Login válido e inválido
  - Validação de token JWT
- **Torcedores:**
  - Cadastro, listagem, busca e exclusão
  - Restrições de acesso (torcedor vs admin)
  - Evitar duplicidade de dados
- **Jogos:**
  - Criação, listagem, atualização e exclusão
  - Validação de data e duplicidade
  - Permissões de admin
- **Frequências (Presença):**
  - Registro de presença
  - Evitar duplicidade
  - Cálculo de pontuação e categoria de fidelidade
  - Visualização de estatísticas por perfil (torcedor/admin)

### 3.2 Funcionalidades fora do escopo
- Interface gráfica (front-end)
- Integração com banco persistente (atualmente em memória)
- Notificações externas (e-mail, push)

---

## 4. Estratégia de Teste

### 4.1 Tipos de Teste
- **Funcionais:**
  - Validação de endpoints REST
  - Regras de negócio do cadastro de torcedores e jogos
  - Registro de presença e cálculo de pontuação
- **Não Funcionais:**
  - Performance básica (tempo de resposta dos endpoints)
  - Testes de carga simples
- **Segurança:**
  - Validação de acesso baseado em token JWT
  - Restrições de perfil (torcedor/admin)
- **Teste de Integração:**
  - Fluxo completo de criação de torcedor → login → registro de presença → estatísticas

### 4.2 Critérios de Entrada
- Ambiente de teste preparado
- Servidor local rodando (`npm start`)
- Banco de dados em memória limpo
- Testes unitários validados via Mocha/Supertest

### 4.3 Critérios de Saída
- Todos os casos de teste executados
- Nenhum bug crítico não resolvido
- Cobertura mínima de endpoints principais (>95%)
- Relatório de testes gerado com Mochawesome

---

## 5. Ambiente de Teste
- **Servidor de Teste:** Local (`http://localhost:3000`)
- **Banco de Dados:** In-memory arrays
- **Linguagem e Frameworks:** Node.js, Mocha, Chai, Supertest, dotenv
- **Ferramentas de QA:** Mochawesome para relatórios

---

## 6. Estrutura de Casos de Teste
- **Referência:** ISO-29119-3
- **Formato:**
  - ID do CT
  - Rastreabilidade com User Story
  - Pré-condições
  - Passos
  - Resultado esperado
  - Pós-condições
  - Prioridade (Alta 🔴 / Média 🟠 / Baixa 🟢)
- **Cobertura:**
  - Autenticação, Torcedores, Jogos, Frequências

---

## 7. Riscos e Mitigações
| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Banco em memória não persistente | Alto | Recriar dados antes de cada teste, usar fixtures JSON |
| Erros de autenticação | Médio | Validar token JWT e testes de acesso restrito |
| Dados duplicados em testes | Médio | Limpar arrays e usar dados únicos por teste |
| Dependência de ambiente local | Médio | Garantir versão Node.js consistente e .env configurado |

---

## 8. Responsabilidades
- **QA:** Planejamento, execução de testes e geração de relatórios.
- **Desenvolvimento:** Correção de bugs reportados.
- **Gerência Técnica:** Aprovação do plano de teste e priorização de correções.

---

## 9. Cronograma
| Atividade | Data Início | Data Fim |
|-----------|------------|----------|
| Preparação do ambiente de teste | 06/11/2025 | 06/11/2025 |
| Criação de casos de teste | 06/11/2025 | 07/11/2025 |
| Execução de testes funcionais | 07/11/2025 | 08/11/2025 |
| Execução de testes de integração | 08/11/2025 | 09/11/2025 |
| Análise de resultados e relatório | 09/11/2025 | 09/11/2025 |

---

## 10. Entregáveis
- Casos de teste detalhados (.md)
- Relatórios de execução (Mochawesome)
- Registro de bugs
- Resumo de cobertura de testes

---

## 11. Aprovação
- Este plano de teste será aprovado após validação da gerência técnica e QA lead.

