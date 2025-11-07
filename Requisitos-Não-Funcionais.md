# ❣️⚫ FielScore – Requisitos Não Funcionais (RNF) ❣️⚪

> Documento em Markdown para subir na Wiki do GitHub.  

O sistema foi desenvolvido para atender integralmente os seguintes **Requisitos Não Funcionais**, garantindo **qualidade, confiabilidade e manutenibilidade** do backend (APIs).  

> Observação: nesta etapa do projeto, será entregue **apenas o backend (APIs)**. O frontend será implementado futuramente, garantindo integração completa com a interface de usuário.

---

## 🛠️ Lista de Requisitos Não Funcionais

**RNF01 – Performance**  
- Resposta da API em até **500ms** para 95% dos endpoints em ambiente de teste local.

**RNF02 – Segurança**  
- Autenticação via **JWT** para todas as rotas protegidas.  
- Validação de perfil de acesso (**torcedor/admin**) para restrição de operações.  
- Nenhum dado sensível, como senha, deve ser retornado nas respostas da API.

**RNF03 – Confiabilidade**  
- Registro de presença e cadastro de torcedores/jogos persistidos corretamente na memória enquanto a aplicação estiver rodando.  
- Evitar duplicidade de dados (torcedor, jogos, presenças).

**RNF04 – Usabilidade**  
- Endpoints devem retornar **mensagens de erro claras e padronizadas**.  
- Estrutura **JSON consistente** em todas as respostas.

**RNF05 – Portabilidade**  
- Sistema deve rodar em **Node.js (LTS)** e ser executável em **Windows, Linux e MacOS**.  
- Variáveis de ambiente configuráveis via `.env`.

**RNF06 – Escalabilidade**  
- Backend modularizado para facilitar inclusão futura de **banco persistente** ou novas funcionalidades.

**RNF07 – Manutenibilidade**  
- Código organizado em **rotas, controll**
