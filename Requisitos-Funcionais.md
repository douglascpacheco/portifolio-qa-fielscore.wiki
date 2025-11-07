# Requisitos Funcionais — FielScore

> Documento em formato Markdown para subir na Wiki do GitHub.

## Índice

* [[Visão Geral](https://chatgpt.com/c/690d3e12-ce80-832b-9888-5cc01372b7d6#vis%C3%A3o-geral)](#visão-geral)
* [[Lista de Requisitos Funcionais](https://chatgpt.com/c/690d3e12-ce80-832b-9888-5cc01372b7d6#lista-de-requisitos-funcionais)](#lista-de-requisitos-funcionais)

## Visão Geral

Este documento reúne os **Requisitos Funcionais (RF)** do sistema **FielScore** — Sistema de Controle de Frequência do Torcedor nos Jogos do Corinthians. Os requisitos seguem uma numeração única para referência em casos de teste, documentação e rastreabilidade.

> Observação: as rotas, regras e exemplos utilizados para definição dos RFs estão alinhados com o README e a especificação OpenAPI (Swagger) do projeto.

## Lista de Requisitos Funcionais

1. **RF01 – Login de Usuário**
   Permitir que torcedores e administradores realizem login informando e-mail e senha, retornando um token JWT para acesso às rotas protegidas.

2. **RF02 – Validação de Credenciais**
   Validar e-mail e senha informados no login, retornando erro 401 quando as credenciais forem inválidas ou o usuário não existir.

3. **RF03 – Cadastro de Torcedor**
   Permitir o cadastro de um novo torcedor com os campos `nr_ft`, `nome`, `email` e `senha`, garantindo unicidade de `email` e `nr_ft`. Retornar 201 em caso de sucesso e 400 em caso de dados inválidos ou duplicados.

4. **RF04 – Consulta de Torcedores**
   Permitir que o **admin** visualize todos os torcedores e que o **torcedor** visualize apenas o próprio cadastro (controle de acesso por perfil). Retornar 200 em caso de sucesso e 403 quando houver tentativa de acesso indevido.

5. **RF05 – Consulta de Torcedor por nr_ft**
   Permitir buscar um torcedor específico informando o `nr_ft`. Respeitar controle de acesso (admin acessa qualquer torcedor; torcedor acessa apenas o próprio registro). Retornar 200 quando encontrado, 403 para acesso indevido e 404 se não existir.

6. **RF06 – Exclusão de Torcedor**
   Permitir que apenas o **admin** delete o cadastro de um torcedor existente. Retornar 204 em sucesso, 403 para tentativa por usuário sem permissão e 404 se não existir.

7. **RF07 – Cadastro de Jogo**
   Permitir que o **admin** cadastre novos jogos com os campos `data`, `categoria`, `adversario`, `local` e `competicao`. Retornar 201 em caso de sucesso.

8. **RF08 – Restrições de Cadastro de Jogo**
   Validar duplicidade de jogos e impedir cadastro de jogos com data anterior a mais de 30 dias da data atual. Retornar 400 ou 409 conforme a violação.

9. **RF09 – Listagem de Jogos**
   Permitir que qualquer usuário (não autenticado também) visualize a lista de jogos cadastrados. Disponibilizar filtros opcionais por `data`, `competicao` e `adversario`. Retornar 200.

10. **RF10 – Atualização de Jogo**
    Permitir que o **admin** atualize os dados de um jogo existente. Tratar 200 (sucesso), 403 (sem permissão), 404 (não encontrado) e 409 (duplicidade).

11. **RF11 – Exclusão de Jogo**
    Permitir que o **admin** delete um jogo existente. Retornar 204 em sucesso, 403 se sem permissão e 404 se não encontrado.

12. **RF12 – Registro de Frequência**
    Permitir registrar a presença de um torcedor em um jogo informando `id_jogo`, `nr_ft` (quando for admin registrando para outro), `tipo_ingresso` e `valor_pago`. Retornar 201 em sucesso.

13. **RF13 – Cálculo Automático de Pontuação**
    Calcular automaticamente a pontuação de cada presença conforme regra:

    * 10 pontos base;
    * +10 pontos se `tipo_ingresso` for `FT` (total 20);
    * +5 pontos se `tipo_ingresso` for `inteira` (total 15);
    * sem bônus se `tipo_ingresso` for `meia` (mantém 10 pontos).

14. **RF14 – Evitar Registro Duplicado**
    Impedir o registro de presença duplicada (mesmo torcedor para o mesmo jogo). Retornar 409 em caso de tentativa duplicada.

15. **RF15 – Consulta de Frequências**
    Permitir listar as presenças de um torcedor. O **admin** pode visualizar todas as frequências; o **torcedor** apenas as suas. Retornar 200 em sucesso e 400 quando parâmetros obrigatórios estiverem faltando.

16. **RF16 – Cálculo de Estatísticas**
    Ao solicitar `includeStats=true`, retornar estatísticas agregadas para o torcedor requisitado: `total_jogos`, `pontuacao_total` e `nivel_fidelidade` (Fazendinha, Pacaembu, Itaquera) conforme faixas definidas.

17. **RF17 – Segurança com JWT**
    Garantir que todas as rotas protegidas exijam um token JWT válido e que o token seja verificado no middleware de autenticação. Retornar 401/403 conforme o caso.

18. **RF18 – Documentação Swagger**
    Disponibilizar a documentação interativa dos endpoints, schemas e exemplos via Swagger UI (`/swagger`).

---

### Observações

* Códigos HTTP exemplificados (200, 201, 204, 400, 401, 403, 404, 409) devem ser usados conforme a especificação OpenAPI já fornecida.
* Estes requisitos servem como base para elaboração dos casos de teste automatizados e para o conteúdo da Wiki/TCC.

---

*Gerado automaticamente a partir dos insumos fornecidos.*