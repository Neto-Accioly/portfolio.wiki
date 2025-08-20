# Plano e Estratégia de Testes – Projeto Jiraiya

Baseado na ISO-29119-3.  

---

## 1. Épico e Estimativa Geral de Esforço em Testes
O **épico** deste ciclo é validar as principais funcionalidades do sistema **Jiraiya**, garantindo a qualidade da gestão de tarefas (Kanban), documentação de casos de teste, controle de bugs, evidências e dashboard de métricas.  

**Estimativa Geral de Esforço:** Alto, considerando múltiplas camadas (frontend, backend, usabilidade e integração).

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição                                                      | Esforço |
|--------|----------------------------------------------------------------|---------|
| US01   | Criar Tarefa no Kanban                                         | Médio   |
| US02   | Mover Tarefa entre Colunas                                     | Médio   |
| US03   | Editar/Excluir Tarefa                                          | Médio   |
| US04   | Visualizar Detalhes da Tarefa em Modal                         | Médio   |
| US05   | Adicionar Comentário com/sem anexo                             | Médio   |
| US06   | Editar/Excluir Comentário                                      | Médio   |
| US07   | Adicionar Caso de Teste em uma Tarefa                          | Alto    |
| US08   | Editar/Excluir Caso de Teste                                   | Médio   |
| US09   | Adicionar Bug a uma Tarefa                                     | Alto    |
| US10   | Editar/Excluir Bug                                             | Médio   |
| US11   | Anexar Evidência (imagem/vídeo) a Bug                          | Alto    |
| US12   | Visualizar Dashboard com métricas                              | Médio   |
| US13   | Visualizar Gráfico Burndown                                    | Médio   |
| US14   | Definir Data de Fim da Sprint                                  | Baixo   |
| US15   | Exibir Contagem Regressiva da Sprint                           | Médio   |
| US16   | Exibir Modal de Confirmação de Exclusão                        | Baixo   |
| US17   | Exibir Modal de Sucesso em Operações                           | Baixo   |
| US18   | Exibir Modal de Boas-Vindas                                    | Baixo   |
| US19   | Responsividade em diferentes dispositivos (Desktop/Mobile)     | Alto    |
| US20   | Garantir Acessibilidade (elementos semânticos e atalhos)       | Alto    |

---

## 3. Condições de Teste e Camadas

### Exemplo de Condições de Teste por User Story:

#### US01 – Criar Tarefa
| ID   | Condição                                                                 | Resultado Esperado                                                     | Camada   |
|------|---------------------------------------------------------------------------|------------------------------------------------------------------------|----------|
| CT01 | Usuário preenche título, descrição, prioridade e tipo em formulário       | Nova tarefa criada e exibida na coluna *Backlog*                       | Frontend |

#### US02 – Mover Tarefa
| ID   | Condição                                                   | Resultado Esperado                                 | Camada   |
|------|-------------------------------------------------------------|---------------------------------------------------|----------|
| CT02 | Usuário arrasta tarefa do *Backlog* para *Em Desenvolvimento* | Tarefa exibida na nova coluna com status atualizado | Frontend |

#### US05 – Adicionar Comentário
| ID   | Condição                                               | Resultado Esperado                          | Camada   |
|------|---------------------------------------------------------|----------------------------------------------|----------|
| CT05 | Usuário adiciona comentário simples                    | Comentário listado na tarefa                 | Frontend |
| CT06 | Usuário adiciona comentário com anexo (imagem/arquivo) | Comentário listado com link/preview do anexo | Frontend |

#### US07 – Adicionar Caso de Teste
| ID   | Condição                                                 | Resultado Esperado                              | Camada   |
|------|-----------------------------------------------------------|------------------------------------------------|----------|
| CT07 | Usuário cria caso de teste vinculado a uma tarefa         | Caso listado na aba *Casos de Teste*            | Backend + Frontend |

#### US09 – Adicionar Bug
| ID   | Condição                                                 | Resultado Esperado                              | Camada   |
|------|-----------------------------------------------------------|------------------------------------------------|----------|
| CT09 | Usuário cria bug com título, descrição e prioridade       | Bug listado na aba *Bugs*                      | Backend + Frontend |
| CT10 | Usuário anexa evidência (imagem/vídeo) a bug              | Evidência visível no modal do bug              | Backend + Frontend |

#### US12 – Dashboard
| ID   | Condição                                               | Resultado Esperado                                                | Camada   |
|------|---------------------------------------------------------|------------------------------------------------------------------|----------|
| CT12 | Sistema possui tarefas concluídas, bugs abertos/fechados | Dashboard exibe métricas atualizadas corretamente                | Frontend |
| CT13 | Casos de teste executados registrados                   | Dashboard mostra percentual de execução                          | Frontend |

#### US14 – Definir Sprint
| ID   | Condição                                      | Resultado Esperado                        | Camada   |
|------|-----------------------------------------------|------------------------------------------|----------|
| CT14 | Usuário define data fim sprint                | Data registrada e exibida no header       | Backend  |
| CT15 | Sistema calcula dias restantes automaticamente | Contagem regressiva exibida corretamente | Frontend |

---

## 4. Missões de Teste Exploratório
- **Missão 1:** Validar criação, movimentação, edição e exclusão de tarefas no Kanban.  
- **Missão 2:** Explorar detalhamento da tarefa, comentários e anexos.  
- **Missão 3:** Explorar documentação de casos de teste (criação, edição, exclusão).  
- **Missão 4:** Explorar fluxo de bugs, incluindo evidências (imagens/vídeos).  
- **Missão 5:** Explorar consistência das métricas do dashboard.  
- **Missão 6:** Testar funcionalidades relacionadas à sprint (data e contagem regressiva).  
- **Missão 7:** Validar modais de confirmação, sucesso e boas-vindas.  
- **Missão 8:** Avaliar responsividade e acessibilidade da plataforma.  

---

## 5. Testes Não-Funcionais

| Tipo             | Teste                                                                   | Resultado Esperado                                                                 |
|------------------|-------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Performance      | Arrastar 100+ tarefas no Kanban                                         | Sistema responde sem travamentos perceptíveis                                     |
| Performance      | Abertura do dashboard com 200+ tarefas registradas                      | Dashboard carrega métricas em < 3 segundos                                        |
| Usabilidade      | Criação de tarefa por usuário iniciante                                 | Usuário entende processo sem necessidade de manual                                |
| Compatibilidade  | Acessar sistema em navegadores (Chrome, Firefox, Edge, Safari)          | Mesma funcionalidade e layout preservado                                          |
| Responsividade   | Testar aplicação em desktop, tablet e mobile                            | Layout adaptado sem perda de funcionalidade                                       |
| Segurança        | Upload de arquivo executável como anexo                                 | Sistema bloqueia anexos perigosos, permitindo apenas imagens/vídeos               |
| Segurança        | Acesso simultâneo de múltiplos usuários                                 | Dados isolados e consistentes                                                     |
| Extensibilidade  | Adicionar nova coluna no Kanban via configuração                        | Sistema mantém integridade sem impacto nas funcionalidades existentes             |

---

## 6. Automação de Testes (Cypress)

| ID   | Condição                                                       | Resultado Esperado                                                             | Camada             |
|------|-----------------------------------------------------------------|--------------------------------------------------------------------------------|--------------------|
| AT01 | Criar tarefa preenchendo título e descrição                     | Nova tarefa aparece no *Backlog*                                               | Frontend           |
| AT02 | Mover tarefa para coluna *Em Desenvolvimento*                   | Tarefa exibida na coluna correta                                               | Frontend           |
| AT03 | Editar título de uma tarefa                                     | Alteração refletida no cartão                                                  | Frontend           |
| AT04 | Excluir tarefa                                                  | Modal de confirmação exibido e tarefa removida                                 | Frontend           |
| AT05 | Adicionar comentário a uma tarefa                               | Comentário listado imediatamente                                               | Frontend           |
| AT06 | Criar caso de teste em uma tarefa                               | Caso listado na aba correspondente                                             | Backend + Frontend |
| AT07 | Criar bug e anexar evidência                                    | Bug listado com evidência visível                                              | Backend + Frontend |
| AT08 | Visualizar dashboard após execução de tarefas e bugs            | Dashboard exibe métricas corretas                                              | Frontend           |
| AT09 | Definir data de sprint                                          | Data exibida corretamente no header                                            | Backend + Frontend |
| AT10 | Acessar aplicação em viewport mobile                           | Layout responsivo exibido corretamente                                         | Frontend           |

---

## 7. Mapeamento dos Dados de Teste

| Dado                 | Tipo                       | Responsável | Status     |
|----------------------|----------------------------|-------------|------------|
| Título da Tarefa     | String (até 100)           | QA          | Disponível |
| Descrição da Tarefa  | Texto livre                | QA          | Disponível |
| Prioridade da Tarefa | Enum (Baixa, Média, Alta)  | QA          | Disponível |
| Tipo da Tarefa       | Enum (Feature, Bug, Teste) | QA          | Disponível |
| Status da Tarefa     | Enum (Backlog, Em Dev...)  | QA          | Disponível |
| Comentário           | Texto + Anexo opcional     | QA          | Disponível |
| Caso de Teste        | Texto livre                | QA          | Disponível |
| Bug (Título/Descrição)| String/Texto livre        | QA          | Disponível |
| Evidência            | Arquivo (imagem/vídeo)     | QA          | Disponível |
| Data Fim da Sprint   | Data (dd/mm/yyyy)          | QA          | Disponível |

---

## 8. Defeitos Conhecidos
*(Nenhum defeito conhecido até o momento)*

---

📌 **Fonte:** Material adaptado a partir do curso *Liderança em Testes de Software* com Júlio de Lima – [juliodelima.com.br](https://juliodelima.com.br)  
