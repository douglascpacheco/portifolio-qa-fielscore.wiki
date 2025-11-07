# 🟣 Épicos e User Stories - FielScore

Esta página documenta os épicos e user stories do FielScore, organizados por módulo, seguindo o padrão de gerenciamento ágil e rastreabilidade para testes.

---

## 🟣 ÉPICO 01 – Autenticação e Segurança
Responsável pelo login de usuários, geração de token JWT e controle de acesso às rotas do sistema.

### US01 – Login de usuário (torcedor/admin)
**Descrição:** Como usuário cadastrado, quero realizar login com email e senha, para obter um token JWT e acessar os recursos do sistema de forma segura.  
**Casos de Teste:** [CT01 - Login válido](#ct01---login-válido), [CT02 - Login inválido](#ct02---login-inválido)

### US02 – Validação de credenciais inválidas
**Descrição:** Como usuário, quero receber uma mensagem de erro ao informar credenciais incorretas, para saber que meu login não foi autorizado.  
**Casos de Teste:** [CT02 - Login inválido](#ct02---login-inválido)

---

## 🟣 ÉPICO 02 – Gerenciamento de Torcedores
Responsável por cadastro, consulta, atualização e exclusão de torcedores, respeitando regras de acesso por perfil.

### US03 – Criar torcedor
**Descrição:** Como torcedor, quero criar meu próprio cadastro informando nr_ft, nome, email e senha, para acessar o sistema.  
**Casos de Teste:** [CT03 - Criar torcedor válido](#ct03---criar-torcedor-válido), [CT04 - Criar torcedor duplicado](#ct04---criar-torcedor-duplicado)

### US04 – Evitar cadastro duplicado
**Descrição:** Como usuário, quero que o sistema impeça a criação de torcedor com email ou nr_ft já existente, para garantir unicidade dos cadastros.  
**Casos de Teste:** [CT04 - Criar torcedor duplicado](#ct04---criar-torcedor-duplicado)

### US05 – Listar torcedores
**Descrição:** Como admin, quero listar todos os torcedores cadastrados; como torcedor, quero visualizar apenas meu próprio cadastro, para garantir acesso adequado às informações.  
**Casos de Teste:** [CT05 - Listar torcedores admin](#ct05---listar-torcedores-admin), [CT06 - Listar torcedor próprio](#ct06---listar-torcedor-próprio)

### US06 – Buscar torcedor por nr_ft
**Descrição:** Como admin ou torcedor, quero buscar um torcedor pelo número Fiel Torcedor, para localizar rapidamente um cadastro específico.  
**Casos de Teste:** [CT07 - Buscar torcedor válido](#ct07---buscar-torcedor-válido), [CT08 - Buscar torcedor inexistente](#ct08---buscar-torcedor-inexistente)

### US07 – Deletar torcedor
**Descrição:** Como admin, quero remover torcedores do sistema, para manter a base de dados atualizada.  
**Casos de Teste:** [CT09 - Deletar torcedor válido](#ct09---deletar-torcedor-válido), [CT10 - Deletar torcedor sem permissão](#ct10---deletar-torcedor-sem-permissão)

---

## 🟣 ÉPICO 03 – Gerenciamento de Jogos
Responsável por cadastro, consulta, atualização e exclusão de jogos do Corinthians.

### US08 – Criar jogo
**Descrição:** Como admin, quero cadastrar jogos com data, categoria, adversário, local e competição, para manter a agenda atualizada.  
**Casos de Teste:** [CT11 - Criar jogo válido](#ct11---criar-jogo-válido), [CT12 - Criar jogo duplicado](#ct12---criar-jogo-duplicado), [CT13 - Criar jogo com data inválida](#ct13---criar-jogo-com-data-inválida)

### US09 – Evitar jogos duplicados
**Descrição:** Como admin, quero que o sistema impeça cadastro de jogos com mesma data, categoria e adversário, para evitar duplicidade.  
**Casos de Teste:** [CT12 - Criar jogo duplicado](#ct12---criar-jogo-duplicado)

### US10 – Listar jogos
**Descrição:** Como usuário, quero visualizar a lista de jogos cadastrados, podendo aplicar filtros por data, competição ou adversário, para localizar partidas específicas.  
**Casos de Teste:** [CT14 - Listar jogos](#ct14---listar-jogos)

### US11 – Atualizar jogo
**Descrição:** Como admin, quero atualizar informações de um jogo existente, para corrigir dados ou atualizar detalhes do evento.  
**Casos de Teste:** [CT15 - Atualizar jogo válido](#ct15---atualizar-jogo-válido), [CT16 - Atualizar jogo duplicado](#ct16---atualizar-jogo-duplicado)

### US12 – Deletar jogo
**Descrição:** Como admin, quero remover jogos do sistema, para manter a agenda atualizada.  
**Casos de Teste:** [CT17 - Deletar jogo válido](#ct17---deletar-jogo-válido), [CT18 - Deletar jogo sem permissão](#ct18---deletar-jogo-sem-permissão)

---

## 🟣 ÉPICO 04 – Registro de Frequência (Presença)
Responsável por registrar presença de torcedores nos jogos e calcular pontuação/fidelidade.

### US13 – Registrar presença em jogo
**Descrição:** Como torcedor, quero registrar minha presença em um jogo informando tipo de ingresso e valor pago, para contabilizar pontos de fidelidade.  
**Casos de Teste:** [CT19 - Registrar presença válida](#ct19---registrar-presença-válida)

### US14 – Evitar presença duplicada
**Descrição:** Como sistema, quero impedir que um torcedor registre presença duplicada para o mesmo jogo, para manter integridade dos dados.  
**Casos de Teste:** [CT20 - Registrar presença duplicada](#ct20---registrar-presença-duplicada)

### US15 – Registrar presença com data inválida
**Descrição:** Como sistema, quero bloquear registros de presença para jogos com data maior que 30 dias anterior, para manter consistência temporal.  
**Casos de Teste:** [CT21 - Registrar presença com data inválida](#ct21---registrar-presença-com-data-inválida)

### US16 – Listar frequências e estatísticas (admin)
**Descrição:** Como admin, quero visualizar todas as presenças e estatísticas dos torcedores, para monitorar engajamento e fidelidade.  
**Casos de Teste:** [CT22 - Listar frequências admin](#ct22---listar-frequências-admin)

### US17 – Listar frequências e estatísticas (torcedor)
**Descrição:** Como torcedor, quero visualizar apenas minhas próprias presenças e pontuação, para acompanhar meu nível de fidelidade.  
**Casos de Teste:** [CT23 - Listar frequências torcedor](#ct23---listar-frequências-torcedor)

### US18 – Categorizar fidelidade
**Descrição:** Como sistema, quero classificar torcedores em categorias (Fazendinha, Pacaembu, Itaquera) com base na pontuação, para identificar níveis de engajamento.  
**Casos de Teste:** [CT24 - Verificar categoria de fidelidade](#ct24---verificar-categoria-de-fidelidade)
