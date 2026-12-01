# Plano de Testes — APP INCLUA

## 1. Objetivo
Garantir a qualidade, estabilidade, segurança e acessibilidade de todas as funcionalidades do **APP INCLUA**, validando os fluxos de uso dos três perfis de acesso (**Aluno**, **Funcionário/Instrutor** e **Administrador**), a persistência de dados no **Supabase** (PostgreSQL, Auth, Storage e RLS) e o comportamento responsivo da interface em produção (Vercel).

---

## 2. Escopo dos Testes
O plano abrange as seguintes entregas e módulos do sistema:
* **Autenticação e Controle de Acesso (RBAC):** Login por e-mail/senha, login social (Google OAuth), recuperação de senha e redirecionamento por perfil (`student`, `employee`, `admin`).
* **Perfil e Acessibilidade:** Upload de foto de perfil via Supabase Storage (`avatars`), dados antropométricos e sinalização de necessidades específicas (mobilidade reduzida, deficiência visual, auditiva e intelectual).
* **Fichas de Treino e Prescrição:** Criação/edição de treinos próprios pelo aluno, prescrição de fichas adaptadas por professores (com exibição de autoria), execução de treino ativo com cronômetro e consulta de adaptações por exercício.
* **Agenda de Aulas e Inscrições:** Agendamento e cancelamento de vagas por alunos, controle automático de vagas disponíveis, visualização de alunos inscritos e restrição de edição de turmas por autoria (`created_by`) ou permissão administrativa.
* **Relato e Gestão de Ocorrências:** Registro de ocorrências pelos alunos (com validação de integridade) e triagem/atualização de status (`Aberta`, `Em Análise`, `Resolvida`) pela equipe.
* **Painel Administrativo e Gestão de Equipe:** Cadastro de funcionários com definição de cargo e salário, cálculo da folha salarial, gestão do catálogo de exercícios e adaptações.

---

## 3. Estratégia e Tipos de Testes
1. **Testes Funcionais (Caixa-Preta):** Validação de cada requisito a partir da interface do usuário, verificando entradas, ações e saídas esperadas.
2. **Testes de Permissão e Segurança (RLS):** Verificação de isolamento de dados entre perfis (garantindo que alunos não editem aulas e que professores alterem apenas suas próprias turmas).
3. **Testes de Integração:** Validação da comunicação entre o frontend (React/Vite) e os serviços do Supabase (Database, RPCs, Triggers e Storage).
4. **Testes de Usabilidade e Responsividade:** Verificação da navegação, legibilidade, alternância de tema (Claro/Escuro) e adaptação de layout em dispositivos móveis e desktop.

---

## 4. Ambiente de Testes
* **Frontend:** React + Vite hospedado na **Vercel** (`HTTPS`).
* **Backend / Banco de Dados:** **Supabase** (PostgreSQL com Row Level Security ativo e bucket público `avatars`).
* **Navegadores:** Google Chrome, Microsoft Edge e Safari/Chrome Mobile.
* **Resoluções Testadas:** Desktop (`1366x768` / `1920x1080`) e Mobile (`375x812` / `412x915`).

---

## 5. Matriz de Casos de Teste

### 5.1. Módulo de Autenticação e Perfil

| ID | Cenário de Teste | Perfil | Passos para Execução | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Cadastro e login com e-mail/senha | Aluno | 1. Acessar tela inicial.<br>2. Criar conta com nome, e-mail e senha.<br>3. Realizar login. | Conta criada, sessão iniciada e redirecionamento para a tela `Início` do aluno. | Aprovado |
| **CT-02** | Login com Google OAuth | Todos | 1. Clicar em "Continuar com Google".<br>2. Selecionar conta Google autorizada. | Autenticação concluída e retorno para a URL de produção sem erro de redirecionamento. | Aprovado |
| **CT-03** | Upload de foto de perfil (Storage) | Aluno | 1. Acessar aba `Perfil`.<br>2. Clicar em "Alterar Foto de Perfil" e selecionar imagem (JPG/PNG até 3 MB). | Imagem enviada ao bucket `avatars`, URL salva em `profiles.avatar_url` e foto exibida no cabeçalho. | Aprovado |
| **CT-04** | Cadastro de necessidades específicas | Aluno | 1. Na aba `Perfil`, informar peso, altura e ativar toggles de deficiência.<br>2. Clicar em "Salvar Dados". | Dados persistidos em `student_details` e exibidos como selos (badges) para a equipe. | Aprovado |

---

### 5.2. Módulo de Treinos e Adaptações

| ID | Cenário de Teste | Perfil | Passos para Execução | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-05** | Criação de treino próprio | Aluno | 1. Acessar `Treinos` → `+ Novo`.<br>2. Preencher nome/descrição e adicionar exercícios do catálogo. | Ficha criada e vinculada ao aluno com opções de editar e excluir. | Aprovado |
| **CT-06** | Prescrição de treino para aluno | Funcionário / Admin | 1. Acessar `Alunos` → `Gerenciar Treinos` de um aluno.<br>2. Criar nova ficha e adicionar exercícios. | Ficha salva no banco com `created_by` do professor; no app do aluno exibe *"Prescrito por Prof. [Nome]"*. | Aprovado |
| **CT-07** | Consulta de adaptação de exercício | Aluno | 1. Abrir um treino e clicar em um exercício.<br>2. Clicar em "ADAPTAR EXERCÍCIO" e selecionar a deficiência. | Exibição das instruções adaptadas vinculadas ao exercício no catálogo. | Aprovado |
| **CT-08** | Execução e finalização de treino | Aluno | 1. Clicar em "INICIAR TREINO".<br>2. Marcar exercícios concluídos e clicar em "Finalizar treino". | Cronômetro contabiliza o tempo, registro salvo em `workout_logs` e contador "Treinos feitos" incrementado. | Aprovado |

---

### 5.3. Módulo de Agenda de Aulas e Regras de Autoria

| ID | Cenário de Teste | Perfil | Passos para Execução | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-09** | Criação de nova aula na agenda | Funcionário / Admin | 1. Acessar `Gerenciar/Conteúdo` → `Nova Aula`.<br>2. Preencher dados, vagas e salvar. | Aula cadastrada em `gym_classes` com `created_by` preenchido e visível na aba `Agenda`. | Aprovado |
| **CT-10** | Inscrição e cancelamento em aula | Aluno | 1. Abrir aula na `Agenda` e clicar em "Confirmar Inscrição".<br>2. Depois, testar "Cancelar Inscrição". | Registro gravado/removido em `class_bookings` e vagas descontadas/devolvidas automaticamente via trigger. | Aprovado |
| **CT-11** | Visualização de alunos inscritos | Funcionário / Admin | 1. Abrir uma turma na `Agenda`.<br>2. Verificar seção "Alunos Inscritos". | Lista exibe corretamente a quantidade e o nome completo de todos os alunos inscritos na turma. | Aprovado |
| **CT-12** | Restrição de edição de aula por criador | Funcionário | 1. Abrir aula criada por si mesmo.<br>2. Abrir aula criada por outro instrutor. | Botões `Editar Aula` e `Excluir` aparecem apenas na própria aula; na aula de terceiros exibe apenas leitura de inscritos. | Aprovado |
| **CT-13** | Edição irrestrita de aulas | Admin | 1. Abrir qualquer aula na `Agenda` (independentemente de quem criou). | Admin visualiza os botões `Editar Aula` e `Excluir` e consegue alterar todas as turmas. | Aprovado |

---

### 5.4. Módulo de Ocorrências e Segurança

| ID | Cenário de Teste | Perfil | Passos para Execução | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-14** | Registro de ocorrência pelo aluno | Aluno | 1. Na tela `Início`, clicar em "RELATAR OCORRÊNCIA".<br>2. Selecionar categoria, local, descrição ($\ge 3$ caracteres) e enviar. | Ocorrência salva em `safety_reports` com status `open` e contador "Hits feitos" atualizado. | Aprovado |
| **CT-15** | Validação de tamanho mínimo da descrição | Aluno | 1. Tentar enviar ocorrência com menos de 3 caracteres na descrição. | Formulário bloqueia envio no frontend e banco mantém integridade via constraint `safety_report_description_length`. | Aprovado |
| **CT-16** | Triagem e resolução de ocorrência | Funcionário / Admin | 1. Acessar `Ocorrências`, abrir um relato.<br>2. Adicionar observação e alterar status para `Em Análise` / `Resolvida`. | Status e notas atualizados em tempo real no painel e contadores de alertas abertos recalculados. | Aprovado |

---

### 5.5. Módulo Administrativo (Equipe e Catálogo)

| ID | Cenário de Teste | Perfil | Passos para Execução | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-17** | Cadastro de funcionário e folha salarial | Admin | 1. Acessar `Pessoas` → `Funcionários`.<br>2. Cadastrar nome, e-mail, senha, cargo e salário. | Usuário criado no Auth com role `employee`, dados salvos em `staff_details` e soma da folha salarial atualizada. | Aprovado |
| **CT-18** | Edição de catálogo e adaptações | Funcionário / Admin | 1. Acessar `Editar Catálogo`, selecionar um exercício.<br>2. Alterar dados ou adicionar nova adaptação. | Alterações refletidas no catálogo e propagadas para as fichas de treino vinculadas. | Aprovado |

---

## 6. Critérios de Aceitação e Encerramento
O ciclo de testes é considerado **concluído e aprovado** quando:
* **100%** dos casos de teste críticos (autenticação, persistência de dados, inscrições em aulas, prescrição de treinos e regras de permissão RLS) estiverem com status **Aprovado**.
* Não houver falhas de bloqueio (erros de console, loops de recursão em políticas RLS ou falhas de build no ambiente de produção).
* Todos os perfis (`student`, `employee` e `admin`) navegarem de forma fluida tanto em dispositivos móveis quanto em desktop.