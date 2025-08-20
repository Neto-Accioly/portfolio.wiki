# **Análise Geral do Projeto**

**Jiraiya** é uma plataforma web para gestão de projetos, focada em Kanban, documentação de casos de teste, controle de bugs, evidências e métricas de acompanhamento. O sistema é moderno, responsivo e pensado para equipes ágeis.

## 1. Requisitos Funcionais

### 1.1. Gestão de Tarefas (Kanban)

- O sistema deve permitir criar tarefas com título, descrição, prioridade e tipo.
- As tarefas devem ser movidas entre as colunas do Kanban via drag & drop.
- As colunas do Kanban são: **Backlog**, **Pendente Para Dev**, **Em Desenvolvimento**, **Code Review**, **Pendente para QA**, **Em Testes**, **Fixing**, **Pronto**.
- Deve ser possível editar e excluir tarefas.
- Cada tarefa deve ter um status e prioridade visíveis.
- Deve ser possível filtrar e visualizar tarefas por status.

### 1.2. Detalhes da Tarefa

- Ao abrir uma tarefa, deve ser exibido um modal com:
  - Edição dos dados da tarefa.
  - Comentários (com anexos).
  - Abas para Documentação (casos de teste) e Bugs.
  - Botão para excluir a tarefa.

### 1.3. Comentários

- Usuários podem adicionar comentários em tarefas.
- Comentários podem ter anexos (arquivos).
- Deve ser possível editar e excluir comentários.

### 1.4. Documentação de Casos de Teste

- Cada tarefa pode ter múltiplos casos de teste documentados.
- Casos de teste possuem descrição e podem ser editados/excluídos.

### 1.5. Gestão de Bugs

- Cada tarefa pode ter múltiplos bugs associados.
- Bugs possuem título, descrição, prioridade e status.
- Deve ser possível adicionar, editar e excluir bugs.
- É possível anexar evidências (imagens ou vídeos) a bugs.

### 1.6. Evidências

- Usuários podem anexar evidências (imagens/vídeos) a bugs.
- Evidências são exibidas no modal do bug.

### 1.7. Dashboard e Métricas

- O sistema possui um dashboard com:
  - Percentual de casos de teste executados.
  - Quantidade de bugs abertos/fechados.
  - Quantidade de tarefas concluídas/total.
  - Gráfico burndown simples (tarefas concluídas vs. pendentes).

### 1.8. Sprint e Contagem Regressiva

- Usuário pode definir a data de fim da sprint.
- O sistema exibe a contagem regressiva de dias restantes.

### 1.9. Modais de Confirmação e Sucesso

- Modais para confirmação de exclusão de tarefas.
- Modais para sucesso ao adicionar evidências.

### 1.10. Responsividade e Acessibilidade

- O sistema deve ser responsivo para uso em desktop e mobile.
- Deve utilizar elementos semânticos e acessíveis.

---

## 2. Requisitos Não Funcionais

- O sistema deve ser desenvolvido em **HTML, CSS e JavaScript puro**.
- O layout deve ser moderno, limpo e agradável.
- O código deve ser organizado, com separação clara entre estrutura, estilo e lógica.
- O sistema deve ser fácil de usar, com feedback visual para ações do usuário.
- O sistema deve ser facilmente extensível para novas funcionalidades.

---

## 3. Requisitos de Interface

- **Header:** Exibe logo, nome do sistema, controles de sprint e botão para dashboard.
- **Toolbar:** Formulário para adicionar nova tarefa.
- **Kanban:** Quadro com colunas e cartões de tarefa.
- **Modais:** Para detalhes de tarefa, dashboard, edição de bugs, comentários, evidências, confirmação e boas-vindas.
- **Footer:** Informações sobre o sistema e atalhos.

---

## 4. Requisitos de Segurança

- O sistema não armazena dados sensíveis.
- Os arquivos anexados são apenas para visualização local (não há upload para servidor).

---

## 5. Requisitos de Usabilidade

- Dicas rápidas e atalhos visíveis para o usuário.
- Feedback visual em todas as ações (adição, edição, exclusão).
- Navegação intuitiva entre tarefas, bugs, casos de teste e dashboard.


