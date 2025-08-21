# Jiraiya – Análise Geral do Projeto

**Jiraiya** é uma plataforma web para gestão de projetos, focada em Kanban, documentação de casos de teste, controle de bugs, evidências e métricas de acompanhamento. O sistema é moderno, responsivo e pensado para equipes ágeis.

---

## Requisitos

| Código    | Funcionalidade                                         | Descrição                                                                                   | Critérios de Aceite                                                                                                    |
|-----------|--------------------------------------------------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| REQ-001   | Report de Bugs                                         | Permitir o registro, edição, exclusão e visualização de bugs associados a tarefas, incluindo anexos de evidências. | - É possível criar, editar e excluir bugs em tarefas.<br>- Bugs exibem título, descrição, prioridade e status.<br>- É possível anexar imagens/vídeos a bugs.<br>- Evidências ficam visíveis no modal do bug. |
| REQ-002   | Kanban com Drag & Drop e WIP                           | Permitir criar, editar, excluir e mover tarefas entre colunas do Kanban via drag & drop, com limite WIP. | - Tarefas podem ser criadas, editadas e excluídas.<br>- Tarefas podem ser movidas entre colunas por drag & drop.<br>- A coluna "Em Desenvolvimento" limita a 3 tarefas.<br>- Cada tarefa recebe um ID único. |
| REQ-003   | Edição de Tarefas                                      | Permitir editar todos os campos de uma tarefa já criada.                                    | - Todos os campos de uma tarefa podem ser editados.<br>- Alterações são refletidas imediatamente no Kanban.            |
| REQ-004   | Comentários com Anexos                                 | Permitir adicionar, editar, excluir e anexar arquivos em comentários de tarefas.            | - É possível adicionar, editar e excluir comentários.<br>- Comentários aceitam anexos de imagem/vídeo.<br>- Anexos ficam disponíveis para visualização local. |
| REQ-005   | Casos de Teste                                         | Permitir documentar, editar e excluir casos de teste vinculados a tarefas.                  | - É possível adicionar, editar e excluir casos de teste em cada tarefa.<br>- Casos de teste são listados na aba "Documentação". |
| REQ-006   | Evidências                                             | Permitir anexar imagens/vídeos como evidências a bugs, exibindo-as no modal do bug.         | - Apenas imagens e vídeos podem ser anexados.<br>- Evidências ficam visíveis no modal do bug.<br>- Modal de sucesso exibido ao salvar evidências. |
| REQ-007   | Dashboard                                              | Exibir métricas de progresso, bugs, tarefas e burndown em um dashboard visual.              | - Dashboard exibe métricas de tarefas concluídas, bugs abertos/fechados e casos de teste executados.<br>- Gráfico burndown é exibido corretamente. |
| REQ-008   | Sprint e Countdown                                     | Permitir definir a data de fim da sprint e exibir a contagem regressiva de dias.            | - Usuário pode definir a data de fim da sprint.<br>- Contagem regressiva de dias é exibida no header.                   |
| REQ-009   | Boas‑vindas                                            | Exibir modal de boas-vindas na primeira visita do usuário.                                  | - Modal de boas-vindas é exibido apenas na primeira visita.<br>- Usuário pode fechar o modal e iniciar o uso normalmente. |
| REQ-010   | IDs de Tarefas                                         | Exibir IDs únicos e sequenciais em cada tarefa.                                             | - Cada tarefa recebe um ID único e sequencial.<br>- ID é exibido no card da tarefa.                                     |
| REQ-011   | Seleção de Bug para Evidências                         | Permitir selecionar o bug ao qual as evidências serão anexadas.                             | - Usuário pode escolher o bug antes de anexar evidências.<br>- Evidências são vinculadas ao bug selecionado.            |
| REQ-012   | Confirmação de Exclusão                                | Exibir modal de confirmação ao excluir tarefas.                                             | - Modal de confirmação é exibido ao tentar excluir uma tarefa.<br>- Exclusão só ocorre após confirmação do usuário.      |
| REQ-013   | Sucesso ao Salvar Evidências                           | Exibir modal de sucesso ao salvar evidências em um bug.                                     | - Modal de sucesso é exibido após salvar evidências.<br>- Informações do bug e evidências são apresentadas no modal.    |
| REQ-014   | Edição de Caso de Teste                                | Permitir editar casos de teste já cadastrados.                                              | - Casos de teste podem ser editados.<br>- Alterações são refletidas imediatamente na lista de casos de teste.           |
| REQ-015   | Edição de Bug                                          | Permitir editar bugs já cadastrados.                                                        | - Bugs podem ser editados.<br>- Alterações são refletidas imediatamente na lista de bugs.                               |
| REQ-016   | Edição de Comentário                                   | Permitir editar comentários já cadastrados.                                                 | - Comentários podem ser editados.<br>- Alterações são refletidas imediatamente na lista de comentários.                 |
| REQ-017   | Atalhos e Interações                                   | Oferecer atalhos e dicas rápidas para navegação e ações.                                    | - Atalhos e dicas rápidas são exibidos na interface.<br>- Usuário pode navegar e executar ações rapidamente.            |
| REQ-018   | Responsividade e Acessibilidade                        | Garantir uso em desktop/mobile e acessibilidade por teclado/leitores de tela.               | - Sistema funciona corretamente em diferentes dispositivos.<br>- Todos os elementos são acessíveis por teclado e leitores de tela. |

---

## 2. Requisitos Não Funcionais

| Código    | Descrição                                                                                   | Critérios de Aceite                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| RNF-001   | O sistema deve ser desenvolvido em HTML, CSS e JavaScript puro.                             | - Não utiliza frameworks ou bibliotecas externas.<br>- Todo o código-fonte é entregue em arquivos HTML, CSS e JS puros. |
| RNF-002   | O layout deve ser moderno, limpo e agradável.                                               | - Interface visualmente organizada, com cores e espaçamentos agradáveis.<br>- Elementos alinhados e legíveis em todas as telas. |
| RNF-003   | O código deve ser organizado, com separação clara entre estrutura, estilo e lógica.         | - HTML, CSS e JS estão separados em arquivos distintos.<br>- Não há código misturado entre camadas.   |
| RNF-004   | O sistema deve ser fácil de usar, com feedback visual para ações do usuário.                | - Todas as ações (criar, editar, excluir, mover) exibem feedback visual imediato.<br>- Modais, tooltips e mensagens de confirmação são utilizados. |
| RNF-005   | O sistema deve ser facilmente extensível para novas funcionalidades.                        | - Novas colunas, campos ou fluxos podem ser adicionados sem reescrever o sistema.<br>- Estrutura modular e comentada. |

---

## 3. Requisitos de Interface

| Código    | Descrição                                                                                   | Critérios de Aceite                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| RI-001    | Header: Exibe logo, nome do sistema, controles de sprint e botão para dashboard.            | - Header sempre visível no topo.<br>- Logo, nome, campo de data da sprint, botão "Definir" e botão "Dashboard" presentes e funcionais. |
| RI-002    | Toolbar: Formulário para adicionar nova tarefa.                                             | - Formulário com campos obrigatórios (título, prioridade, tipo) e opcionais (descrição).<br>- Botão "Adicionar ao Backlog" disponível. |
| RI-003    | Kanban: Quadro com colunas e cartões de tarefa.                                             | - Todas as colunas do fluxo exibidas.<br>- Cartões de tarefa mostram título, ID, prioridade, tipo e status.<br>- Drag & drop funcional. |
| RI-004    | Modais: Para detalhes de tarefa, dashboard, edição de bugs, comentários, evidências, confirmação e boas-vindas. | - Todos os modais são acessíveis por teclado e mouse.<br>- Modais exibem informações e ações corretas.<br>- Fechamento por botão ou tecla ESC. |
| RI-005    | Footer: Informações sobre o sistema e atalhos.                                              | - Footer sempre visível.<br>- Exibe nome do sistema, funcionalidades e atalhos principais.            |

---

## 4. Requisitos de Usabilidade

| Código    | Descrição                                                                                   | Critérios de Aceite                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| RU-001    | Dicas rápidas e atalhos visíveis para o usuário.                                            | - Dicas e atalhos exibidos no modal de boas-vindas, footer e cards de boas-vindas.<br>- Atalhos funcionam conforme descrito. |
| RU-002    | Feedback visual em todas as ações (adição, edição, exclusão).                               | - Toda ação relevante gera mensagem visual (toast, modal, destaque, etc).                             |
| RU-003    | Navegação intuitiva entre tarefas, bugs, casos de teste e dashboard.                        | - Usuário consegue acessar qualquer funcionalidade em até 2 cliques.<br>- Fluxos não exigem conhecimento prévio. |

---

## 5. Requisitos de Segurança

| Código    | Descrição                                                                                   | Critérios de Aceite                                                                                   |
|-----------|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| RS-001    | O sistema não armazena dados sensíveis.                                                     | - Nenhum dado pessoal, senha ou informação sensível é solicitado ou salvo.<br>- Dados ficam apenas no navegador do usuário. |
| RS-002    | Os arquivos anexados são apenas para visualização local (não há upload para servidor).      | - Uploads de arquivos não enviam dados para servidores externos.<br>- Apenas imagens e vídeos são aceitos como anexos. |

---

## Regras de Negócio

1. **Criação de Tarefas:**  
   - Toda tarefa deve possuir título, prioridade e tipo obrigatórios.
   - Tarefas são criadas inicialmente na coluna "Backlog" e recebem um ID único sequencial.
   - O campo descrição é opcional, mas recomendado para detalhamento.

2. **Movimentação e WIP:**  
   - Tarefas podem ser movidas entre colunas do Kanban via drag & drop.
   - A coluna "Em Desenvolvimento" possui limite de até 3 tarefas (WIP ≤ 3).
   - Não é permitido mover tarefas para colunas não previstas no fluxo.

3. **Edição e Exclusão de Tarefas:**  
   - Tarefas podem ser editadas a qualquer momento, inclusive status, prioridade e tipo.
   - A exclusão de tarefas exige confirmação do usuário via modal.

4. **Comentários:**  
   - Usuários podem adicionar, editar e excluir comentários em tarefas.
   - Comentários podem conter anexos (imagens ou vídeos).
   - Cada comentário está vinculado a uma tarefa específica.

5. **Casos de Teste:**  
   - Cada tarefa pode ter múltiplos casos de teste documentados.
   - Casos de teste podem ser criados, editados e excluídos.
   - A execução dos casos de teste impacta as métricas do dashboard.

6. **Bugs e Evidências:**  
   - Bugs podem ser criados, editados e excluídos, sempre vinculados a uma tarefa.
   - Cada bug pode conter título, descrição, prioridade, status e evidências.
   - Evidências (imagens/vídeos) só podem ser anexadas a bugs existentes.
   - É possível selecionar o bug ao qual as evidências serão anexadas.

7. **Dashboard e Métricas:**  
   - O dashboard exibe métricas de tarefas concluídas, bugs abertos/fechados e percentual de casos de teste executados.
   - O gráfico burndown mostra a evolução de tarefas concluídas vs. pendentes.

8. **Sprint e Countdown:**  
   - O usuário pode definir a data de fim da sprint.
   - O sistema exibe a contagem regressiva de dias restantes até o fim da sprint.

9. **Modais e Feedback Visual:**  
   - Modais são utilizados para confirmação de exclusão, sucesso ao salvar evidências, edição de entidades e boas-vindas.
   - Toda ação relevante gera feedback visual ao usuário.

10. **IDs de Tarefas:**  
    - Cada tarefa recebe um identificador único e sequencial, exibido no card.

11. **Responsividade e Acessibilidade:**  
    - O sistema deve ser totalmente utilizável em desktop, tablet e mobile.
    - Todos os elementos interativos devem ser acessíveis por teclado e leitores de tela.
    - Atalhos e dicas rápidas devem estar visíveis para facilitar a navegação.

12. **Segurança e Privacidade:**  
    - O sistema não armazena dados sensíveis.
    - Anexos são apenas para visualização local, não havendo upload para servidores externos.
    - Apenas arquivos de imagem e vídeo são aceitos como anexos.

13. **Fluxo de Boas-vindas:**  
    - O modal de boas-vindas é exibido apenas na primeira visita do usuário.

---

## User Stories

- **Como** usuário, **quero** criar tarefas com título, prioridade e tipo, **para** organizar o trabalho no Kanban.
- **Como** usuário, **quero** mover tarefas entre colunas do Kanban via drag & drop, **para** refletir o progresso do trabalho.
- **Como** usuário, **quero** editar e excluir tarefas, **para** manter o quadro sempre atualizado.
- **Como** usuário, **quero** adicionar, editar e excluir comentários (com anexos) em tarefas, **para** registrar discussões e informações relevantes.
- **Como** usuário, **quero** documentar, editar e excluir casos de teste em cada tarefa, **para** garantir a qualidade das entregas.
- **Como** usuário, **quero** registrar, editar e excluir bugs vinculados a tarefas, **para** controlar defeitos encontrados.
- **Como** usuário, **quero** anexar evidências (imagens/vídeos) a bugs, **para** facilitar a análise e resolução.
- **Como** usuário, **quero** visualizar métricas e burndown no dashboard, **para** acompanhar o progresso do projeto.
- **Como** usuário, **quero** definir a data de fim da sprint e ver a contagem regressiva, **para** gerenciar prazos.
- **Como** usuário, **quero** receber feedback visual e confirmações ao realizar ações importantes, **para** ter segurança nas operações.
- **Como** usuário, **quero** ver IDs únicos em cada tarefa, **para** facilitar a referência e rastreabilidade.
- **Como** usuário, **quero** acessar o sistema em qualquer dispositivo e com acessibilidade, **para** garantir inclusão e mobilidade.
- **Como** usuário, **quero** receber uma mensagem de boas-vindas na primeira visita, **para** conhecer rapidamente as principais funções.
- **Como** usuário, **quero** utilizar atalhos e dicas rápidas, **para** agilizar minha navegação e uso da ferramenta.