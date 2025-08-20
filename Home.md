# Análise Geral do Projeto

**Jiraiya** é uma plataforma web para gestão de projetos, focada em Kanban, documentação de casos de teste, controle de bugs, evidências e métricas de acompanhamento. O sistema é moderno, responsivo e pensado para equipes ágeis.

---

## 1. Requisitos Funcionais (Backlog)

| Código    | Funcionalidade                                         | Descrição                                                                                   |
|-----------|--------------------------------------------------------|---------------------------------------------------------------------------------------------|
| REQ-001   | Report de Bugs                                         | Permitir o registro, edição, exclusão e visualização de bugs associados a tarefas, incluindo anexos de evidências. |
| REQ-002   | Kanban com Drag & Drop e WIP                           | Permitir criar, editar, excluir e mover tarefas entre colunas do Kanban via drag & drop, com limite WIP. |
| REQ-003   | Edição de Tarefas                                      | Permitir editar todos os campos de uma tarefa já criada.                                    |
| REQ-004   | Comentários com Anexos                                 | Permitir adicionar, editar, excluir e anexar arquivos em comentários de tarefas.            |
| REQ-005   | Casos de Teste                                         | Permitir documentar, editar e excluir casos de teste vinculados a tarefas.                  |
| REQ-006   | Evidências                                             | Permitir anexar imagens/vídeos como evidências a bugs, exibindo-as no modal do bug.         |
| REQ-007   | Dashboard                                              | Exibir métricas de progresso, bugs, tarefas e burndown em um dashboard visual.              |
| REQ-008   | Sprint e Countdown                                     | Permitir definir a data de fim da sprint e exibir a contagem regressiva de dias.            |
| REQ-009   | Boas‑vindas                                            | Exibir modal de boas-vindas na primeira visita do usuário.                                  |
| REQ-010   | IDs de Tarefas                                         | Exibir IDs únicos e sequenciais em cada tarefa.                                             |
| REQ-011   | Seleção de Bug para Evidências                         | Permitir selecionar o bug ao qual as evidências serão anexadas.                             |
| REQ-012   | Confirmação de Exclusão                                | Exibir modal de confirmação ao excluir tarefas.                                             |
| REQ-013   | Sucesso ao Salvar Evidências                           | Exibir modal de sucesso ao salvar evidências em um bug.                                     |
| REQ-014   | Edição de Caso de Teste                                | Permitir editar casos de teste já cadastrados.                                              |
| REQ-015   | Edição de Bug                                          | Permitir editar bugs já cadastrados.                                                        |
| REQ-016   | Edição de Comentário                                   | Permitir editar comentários já cadastrados.                                                 |
| REQ-017   | Atalhos e Interações                                   | Oferecer atalhos e dicas rápidas para navegação e ações.                                    |
| REQ-018   | Responsividade e Acessibilidade                        | Garantir uso em desktop/mobile e acessibilidade por teclado/leitores de tela.               |

---

## 2. Requisitos Não Funcionais

| Código    | Descrição                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|
| RNF-001   | O sistema deve ser desenvolvido em HTML, CSS e JavaScript puro.                             |
| RNF-002   | O layout deve ser moderno, limpo e agradável.                                               |
| RNF-003   | O código deve ser organizado, com separação clara entre estrutura, estilo e lógica.         |
| RNF-004   | O sistema deve ser fácil de usar, com feedback visual para ações do usuário.                |
| RNF-005   | O sistema deve ser facilmente extensível para novas funcionalidades.                        |

---

## 3. Requisitos de Interface

| Código    | Descrição                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|
| RI-001    | Header: Exibe logo, nome do sistema, controles de sprint e botão para dashboard.            |
| RI-002    | Toolbar: Formulário para adicionar nova tarefa.                                             |
| RI-003    | Kanban: Quadro com colunas e cartões de tarefa.                                             |
| RI-004    | Modais: Para detalhes de tarefa, dashboard, edição de bugs, comentários, evidências, confirmação e boas-vindas. |
| RI-005    | Footer: Informações sobre o sistema e atalhos.                                              |

---

## 4. Requisitos de Usabilidade

| Código    | Descrição                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|
| RU-001    | Dicas rápidas e atalhos visíveis para o usuário.                                            |
| RU-002    | Feedback visual em todas as ações (adição, edição, exclusão).                               |
| RU-003    | Navegação intuitiva entre tarefas, bugs, casos de teste e dashboard.                        |

---

## 5. Requisitos de Segurança

| Código    | Descrição                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|
| RS-001    | O sistema não armazena dados sensíveis.                                                     |
| RS-002    | Os arquivos anexados são apenas para visualização local (não há upload para servidor).      |