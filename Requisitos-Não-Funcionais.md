# ⚽ Fiel Score — Requisitos Não Funcionais (RFN)

O sistema foi desenvolvido para atender integralmente os seguintes **Requisitos Não Funcionais**, garantindo **qualidade, confiabilidade e manutenibilidade** do backend (APIs).  

## 🛠️ Lista de Requisitos Não Funcionais

1. **RNF01 – Performance**  
Resposta da API em até **500ms** para 95% dos endpoints em ambiente de teste local.

2. **RNF02 – Segurança**  
Autenticação via **JWT** para todas as rotas protegidas.  
Validação de perfil de acesso (**torcedor/admin**) para restrição de operações.  

3. **RNF03 – Confiabilidade**  
Registro de presença e cadastro de torcedores/jogos persistidos corretamente na memória enquanto a aplicação estiver rodando.  
Evitar duplicidade de dados (torcedor, jogos, presenças).

4. **RNF04 – Usabilidade**  
Endpoints devem retornar **mensagens de erro claras e padronizadas**.  
Estrutura **JSON consistente** em todas as respostas.
