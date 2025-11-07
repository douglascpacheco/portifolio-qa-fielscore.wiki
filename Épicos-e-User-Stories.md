# ⚽ Fiel Score – Épicos e User Stories

> Esta página documenta os épicos e user stories do FielScore, organizados por módulo, seguindo práticas de gerenciamento ágil e rastreabilidade para testes.

---

## ⚫ ÉPICO 01 – Autenticação e Segurança
Responsável pelo login de usuários, geração de token JWT e controle de acesso às rotas do sistema.

### US01 – Login de usuário (torcedor/admin)
**Descrição:** Como usuário cadastrado, quero realizar login com email e senha, para obter um token JWT e acessar os recursos do sistema de forma segura.

### US02 – Validação de credenciais inválidas
**Descrição:** Como usuário, quero receber uma mensagem de erro ao informar credenciais incorretas, para saber que meu login não foi autorizado.

### US03 – Autenticação com usuário não cadastrado
**Descrição:** Como usuário, quero receber uma mensagem de erro ao tentar autenticar com um usuário que não está cadastrado, para ser informado que o login não é válido.

---

## ⚫ ÉPICO 02 – Gerenciamento de Torcedores
Responsável por cadastro, consulta, atualização e exclusão de torcedores, respeitando regras de acesso por perfil.

### US04 – Criar torcedor
**Descrição:** Como torcedor, quero criar meu próprio cadastro informando `nr_ft`, `nome`, `email` e `senha`, para acessar o sistema.

### US05 – Evitar cadastro duplicado
**Descrição:** Como usuário, quero que o sistema impeça a criação de torcedor com email ou `nr_ft` já existente, garantindo unicidade dos cadastros.

### US06 – Listar torcedores
**Descrição:** Como admin, quero listar todos os torcedores cadastrados; como torcedor, quero visualizar apenas meu próprio cadastro.

### US07 – Buscar torcedor por `nr_ft`
**Descrição:** Como admin ou torcedor, quero buscar um torcedor pelo número Fiel Torcedor, para localizar rapidamente um cadastro específico.

### US08 – Deletar torcedor
**Descrição:** Como admin, quero remover torcedores do sistema, mantendo a base de dados atualizada.

---

## ⚫ ÉPICO 03 – Gerenciamento de Jogos
Responsável por cadastro, consulta, atualização e exclusão de jogos do Corinthians.

### US09 – Criar jogo
**Descrição:** Como admin, quero cadastrar jogos com `data`, `categoria`, `adversario`, `local` e `competicao`, para manter a agenda atualizada.

### US10 – Evitar jogos duplicados
**Descrição:** Como admin, quero impedir cadastro de jogos com mesma data, categoria e adversário, para evitar duplicidade.

### US11 – Listar jogos
**Descrição:** Como usuário, quero visualizar a lista de jogos cadastrados, podendo aplicar filtros por `data`, `competicao` ou `adversario`.

### US12 – Atualizar jogo
**Descrição:** Como admin, quero atualizar informações de um jogo existente.

### US13 – Deletar jogo
**Descrição:** Como admin, quero remover jogos do sistema, mantendo a agenda atualizada.

---

## ⚫ ÉPICO 04 – Registro de Frequência (Presença)
Responsável por registrar presença de torcedores nos jogos e calcular pontuação/fidelidade.

### US14 – Registrar presença em jogo
**Descrição:** Como torcedor, quero registrar minha presença em um jogo informando tipo de ingresso e valor pago.

### US15 – Evitar presença duplicada
**Descrição:** Como sistema, quero impedir que um torcedor registre presença duplicada para o mesmo jogo.

### US16 – Listar frequências e estatísticas (admin)
**Descrição:** Como admin, quero visualizar todas as presenças e estatísticas dos torcedores.

### US17 – Listar frequências e estatísticas (torcedor)
**Descrição:** Como torcedor, quero visualizar apenas minhas próprias presenças e pontuação.

### US18 – Categorizar fidelidade
**Descrição:** Como sistema, quero classificar torcedores em categorias (Fazendinha, Pacaembu, Itaquera) com base na pontuação.
