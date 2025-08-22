# Plano e Estratégia de Testes – Projeto Jiraiya

Baseado na ISO-29119-3.

---

## 1. Épico e Estimativa Geral de Esforço em Testes

O **épico** deste ciclo é validar as principais funcionalidades do sistema **Jiraiya**, garantindo a qualidade da gestão de tarefas (Kanban), documentação de casos de teste, controle de bugs, evidências e dashboard de métricas.

**Estimativa Geral de Esforço:** Alto, considerando múltiplas camadas (frontend, usabilidade e integração).

---

## 2. User Stories, Requisitos e Estimativa de Esforço em Testes

| Código   | User Story / Funcionalidade                           | Requisito Relacionado | Esforço |
|----------|-------------------------------------------------------|-----------------------|---------|
| US01     | Criar Tarefa no quadro Kanban                                | REQ-002               | Médio   |
| US02     | Mover Tarefa entre Colunas                            | REQ-002               | Médio   |
| US03     | Editar/Excluir Tarefa                                 | REQ-003, REQ-012      | Médio   |
| US04     | Visualizar Detalhes da Tarefa em Modal                | REQ-002, REQ-003      | Médio   |
| US05     | Adicionar Comentário com/sem anexo                    | REQ-004               | Médio   |
| US06     | Editar/Excluir Comentário                             | REQ-016, REQ-004      | Médio   |
| US07     | Adicionar Caso de Teste em uma Tarefa                 | REQ-005               | Alto    |
| US08     | Editar/Excluir Caso de Teste                          | REQ-014, REQ-005      | Médio   |
| US09     | Adicionar Bug a uma Tarefa                            | REQ-001, REQ-006      | Alto    |
| US10     | Editar/Excluir Bug                                    | REQ-015, REQ-001      | Médio   |
| US11     | Anexar Evidência (imagem/vídeo) a Bug                 | REQ-011, REQ-006      | Alto    |
| US12     | Visualizar Dashboard com métricas                     | REQ-007               | Médio   |
| US13     | Visualizar Gráfico Burndown                           | REQ-007               | Médio   |
| US14     | Definir Data de Fim da Sprint                         | REQ-008               | Baixo   |
| US15     | Exibir Contagem Regressiva da Sprint                  | REQ-008               | Médio   |
| US16     | Exibir Modal de Confirmação de Exclusão               | REQ-012               | Baixo   |
| US17     | Exibir Modal de Sucesso em Operações                  | REQ-013               | Baixo   |
| US18     | Exibir Modal de Boas-Vindas                           | REQ-009               | Baixo   |
| US19     | Responsividade em diferentes dispositivos              | REQ-018               | Alto    |
| US20     | Garantir Acessibilidade (elementos semânticos/atalhos)| REQ-018               | Alto    |
| US21     | IDs de Tarefas                                        | REQ-010               | Médio   |
| US22     | Atalhos e Interações                                  | REQ-017               | Médio   |

---

## 3. Condições de Teste e Camadas

### Exemplo de Condições de Teste por User Story

#### US01 – Criar Tarefa no quadro Kanban (REQ-002)
| ID   | Condição                                                                 | Resultado Esperado                                                     | Camada   |
|------|--------------------------------------------------------------------------|------------------------------------------------------------------------|----------|
| CT01 | Usuário preenche título, descrição e prioridade em formulário      | Nova tarefa criada e exibida na coluna *Backlog*                       | Frontend |

#### US02 – Mover Tarefa entre Colunas (REQ-002)
| ID   | Condição                                                   | Resultado Esperado                                 | Camada   |
|------|------------------------------------------------------------|---------------------------------------------------|----------|
| CT04 | Usuário arrasta tarefa do *Backlog* para *Em Desenvolvimento* | Tarefa exibida na nova coluna com status atualizado | Frontend |

#### US05 – Adicionar Comentário (REQ-004)
| ID   | Condição                                               | Resultado Esperado                          | Camada   |
|------|--------------------------------------------------------|----------------------------------------------|----------|
| CT05 | Usuário adiciona comentário simples                    | Comentário listado na tarefa                 | Frontend |
| CT06 | Usuário adiciona comentário com anexo (imagem/arquivo) | Comentário listado com link/preview do anexo | Frontend |

#### US07 – Adicionar Caso de Teste (REQ-005)
| ID   | Condição                                                 | Resultado Esperado                              | Camada   |
|------|----------------------------------------------------------|------------------------------------------------|----------|
| CT08 | Usuário cria caso de teste vinculado a uma tarefa         | Caso listado na aba *Casos de Teste*            | Frontend |

#### US09 – Adicionar Bug (REQ-001, REQ-006)
| ID   | Condição                                                 | Resultado Esperado                              | Camada   |
|------|----------------------------------------------------------|------------------------------------------------|----------|
| CT11 | Usuário cria bug com título, descrição e prioridade       | Bug listado na aba *Bugs*                       | Frontend |
| CT14 | Usuário anexa evidência (imagem/vídeo) a bug             | Evidência visível no modal do bug               | Frontend |

#### US12 – Dashboard (REQ-007)
| ID   | Condição                                               | Resultado Esperado                                                | Camada   |
|------|--------------------------------------------------------|------------------------------------------------------------------|----------|
| CT15 | Sistema possui tarefas concluídas, bugs abertos/fechados | Dashboard exibe métricas atualizadas corretamente                | Frontend |
| CT15 | Casos de teste executados registrados                   | Dashboard mostra percentual de execução                          | Frontend |

#### US14 – Definir Sprint (REQ-008)
| ID   | Condição                                      | Resultado Esperado                        | Camada   |
|------|-----------------------------------------------|------------------------------------------|----------|
| CT16 | Usuário define data fim sprint                | Data registrada e exibida no header       | Frontend |
| CT16 | Sistema calcula dias restantes automaticamente | Contagem regressiva exibida corretamente | Frontend |

---

# 4. Charters de Teste Exploratório

| Explore                                                                 | Com                                                      | Para                                                                 |
|-------------------------------------------------------------------------|----------------------------------------------------------|----------------------------------------------------------------------|
| Criação, movimentação, edição e exclusão de tarefas no quadro Kanban           | Diferentes combinações de status e interações no quadro  | Validar que o fluxo de gerenciamento de tarefas atende aos requisitos (REQ-002, REQ-003, REQ-012) |
| Detalhamento da tarefa, comentários e anexos                            | Diferentes tipos de arquivos, tamanhos e formatos de texto | Verificar usabilidade, consistência e integridade das informações (REQ-004, REQ-016) |
| Criação, edição e exclusão de casos de teste na documentação            | Diferentes níveis de detalhamento e versões dos testes   | Avaliar rastreabilidade e manutenção das evidências de QA (REQ-005, REQ-014) |
| Fluxo de bugs, incluindo anexos de imagens e vídeos                     | Diferentes navegadores e dispositivos                    | Validar clareza do ciclo de vida do bug e robustez do processo de registro (REQ-001, REQ-006, REQ-011, REQ-015) |
| Métricas apresentadas no dashboard                                      | Diferentes cenários de tarefas concluídas, pendentes e em andamento | Verificar consistência e confiabilidade dos dados exibidos (REQ-007) |
| Funcionalidades relacionadas à sprint (data e contagem regressiva)      | Diferentes durações de sprint e ajustes de calendário    | Garantir previsibilidade e alinhamento com o time de desenvolvimento (REQ-008) |
| Modais de confirmação, sucesso e boas-vindas                            | Diferentes sequências de ações do usuário                | Verificar clareza, timing e impacto na experiência do usuário (REQ-009, REQ-012, REQ-013) |
| Responsividade, identificação de elementos (IDs) e atalhos da plataforma| Diferentes resoluções, navegadores e dispositivos        | Avaliar acessibilidade, consistência de navegação e conformidade técnica (REQ-010, REQ-017, REQ-018) |


---

## 5. Testes Não-Funcionais

| Tipo             | Teste                                                                   | Requisito Relacionado | Resultado Esperado                                                                 |
|------------------|-------------------------------------------------------------------------|-----------------------|-----------------------------------------------------------------------------------|
| Performance      | Arrastar 100+ tarefas no quadro Kanban                                         | REQ-002               | Sistema responde sem travamentos perceptíveis                                     |
| Performance      | Abertura do dashboard com 200+ tarefas registradas                      | REQ-007               | Dashboard carrega métricas em < 3 segundos                                        |
| Usabilidade      | Criação de tarefa por usuário iniciante                                 | REQ-002, RU-001       | Usuário entende processo sem necessidade de manual                                |
| Compatibilidade  | Acessar sistema em navegadores (Chrome, Firefox, Edge, Safari)          | REQ-018               | Mesma funcionalidade e layout preservado                                          |
| Responsividade   | Testar aplicação em desktop, tablet e mobile                            | REQ-018               | Layout adaptado sem perda de funcionalidade                                       |
| Segurança        | Upload de arquivo executável como anexo                                 | RS-002                | Sistema bloqueia anexos perigosos, permitindo apenas imagens/vídeos               |
| Segurança        | Acesso simultâneo de múltiplos usuários                                 | RS-001                | Dados isolados e consistentes                                                     |
| Extensibilidade  | Adicionar nova coluna no Kanban via configuração                        | RNF-005               | Sistema mantém integridade sem impacto nas funcionalidades existentes             |

---

## 6. Automação de Testes (Cypress)

| ID   | Condição                                                       | Requisito Relacionado | Resultado Esperado                                                             | Camada             |
|------|----------------------------------------------------------------|-----------------------|--------------------------------------------------------------------------------|--------------------|
| AT01 | Criar tarefa preenchendo título e descrição                    | REQ-002               | Nova tarefa aparece no *Backlog*                                               | Frontend           |
| AT02 | Mover tarefa para coluna *Em Desenvolvimento*                  | REQ-002               | Tarefa exibida na coluna correta                                               | Frontend           |
| AT03 | Editar título de uma tarefa                                    | REQ-003               | Alteração refletida no cartão                                                  | Frontend           |
| AT04 | Excluir tarefa                                                 | REQ-012               | Modal de confirmação exibido e tarefa removida                                 | Frontend           |
| AT05 | Adicionar comentário a uma tarefa                              | REQ-004               | Comentário listado imediatamente                                               | Frontend           |
| AT06 | Criar caso de teste em uma tarefa                              | REQ-005               | Caso listado na aba correspondente                                             | Frontend           |
| AT07 | Criar bug e anexar evidência                                   | REQ-001, REQ-006      | Bug listado com evidência visível                                              | Frontend           |
| AT08 | Visualizar dashboard após execução de tarefas e bugs           | REQ-007               | Dashboard exibe métricas corretas                                              | Frontend           |
| AT09 | Definir data de sprint                                         | REQ-008               | Data exibida corretamente no header                                            | Frontend           |
| AT10 | Acessar aplicação em viewport mobile                           | REQ-018               | Layout responsivo exibido corretamente                                         | Frontend           |

---

## 7. Mapeamento dos Dados de Teste

| Dado                 | Tipo                       | Exemplos de Valores                                     | Responsável | Status     |
|----------------------|----------------------------|--------------------------------------------------------|-------------|------------|
| Título da Tarefa     | String (até 100)           | "Implementar agenda para reuniões pra centralização das minhas atividades diárias, ainda em análise"          | QA          | Disponível |
| Descrição da Tarefa  | Texto livre                | "Usuário deve conseguir logar com e-mail/senha válidos"| QA          | Disponível |
| Prioridade da Tarefa | Enum (Baixa, Média, Alta)  | Baixa, Média, Alta                                     | QA          | Disponível |
| Tipo da Tarefa       | Enum (Feature, Bug, Teste) | Feature, Bug, Teste                                    | QA          | Disponível |
| Status da Tarefa     | Enum                       | Backlog, Em Desenvolvimento, Em Teste, Concluída       | QA          | Disponível |
| Comentário           | Texto + Anexo opcional     | "Esse bug ocorre apenas no Firefox" + screenshot.png   | QA          | Disponível |
| Caso de Teste        | Texto livre                | "CT01 – Validar login com credenciais válidas"         | QA          | Disponível |
| Bug (Título/Descrição)| String/Texto livre        | Título: "Erro ao mover tarefa"; Descrição: "Tarefa não atualiza de coluna" | QA | Disponível |
| Evidência            | Arquivo (imagem/vídeo)     | evid_bug01.png, video_bug02.mp4                        | QA          | Disponível |
| Data Fim da Sprint   | Data (dd/mm/yyyy)          | 25/08/2025, 30/09/2025                                 | QA          | Disponível |
| Usuários de Teste    | Login/senha fictícios      | user1@test.com / 123456; admin@test.com / admin@123    | QA          | Disponível |
| Arquivos para Upload | Imagens, vídeos, PDF       | teste.png, documento.pdf, evid.mp4                     | QA          | Disponível |

---

## 8. Defeitos Conhecidos

[(Acesse aqui os defeito reportados até o momento)](https://github.com/Neto-Accioly/portfolio/wiki/Reporte-de-defeitos)

---

📌 **Todos os artefatos de teste estão rastreados com os requisitos do backlog (REQ-001, REQ-002, etc.) para garantir rastreabilidade total entre requisitos, testes e documentação.**