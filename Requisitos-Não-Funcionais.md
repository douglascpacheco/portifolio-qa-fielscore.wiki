❣️⚫ FielScore – Requisitos Não Funcionais (RNF) ❣️⚪
O sistema foi desenvolvido para atender integralmente os seguintes requisitos:

🛠️ Lista de Requisitos Não Funcionais

1. RNF01 – Performance:
O sistema deve responder às requisições da API em até 500ms para 95% dos endpoints em ambiente de teste local.

2. RNF02 – Segurança:
- Autenticação via JWT para todas as rotas protegidas.
- Validação de perfil de acesso (torcedor/admin) para restrição de operações.
- Nenhum dado sensível (senha) deve ser retornado em respostas da API.

3. RNF03 – Confiabilidade:
- Registro de presença e cadastro de torcedores/jogos devem ser persistidos corretamente na memória enquanto a aplicação estiver rodando.
- Evitar duplicidade de dados (torcedor, jogos, presenças).

4. RNF04 – Usabilidade:
- Endpoints devem retornar mensagens de erro claras e padronizadas.
- Estrutura JSON consistente em todas as respostas.

5. RNF05 – Portabilidade:
- Sistema deve rodar em Node.js (versão LTS) e ser executável em Windows, Linux e MacOS.
- Variáveis de ambiente configuráveis via `.env`.

6. RNF06 – Escalabilidade:
- Estrutura do backend modularizada para facilitar inclusão futura de banco persistente ou novas funcionalidades.

7. RNF07 – Manutenibilidade:
- Código organizado em rotas, controllers, services e models.
- Testes automatizados implementados com Mocha, Chai e Supertest para facilitar regressão.

8. RNF08 – Disponibilidade:
- API deve estar disponível sempre que o servidor estiver rodando.
- Logs de execução para rastrear falhas durante testes.

9. RNF09 – Compatibilidade:
- Testes automatizados devem ser compatíveis com Mocha e geração de relatórios via Mochawesome.
- Documentação via Swagger acessível em `/swagger`.

10. RNF10 – Internacionalização (futuro):
- Estrutura preparada para tradução de mensagens de resposta, caso necessário.
