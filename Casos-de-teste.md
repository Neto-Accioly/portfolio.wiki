# Casos de Teste – Projeto Jiraiya

Baseado na ISO-29119-3.

---

## CT01 – Criar Tarefa no Jiraiya

**ID:** CT01  
**Título do cenário de teste:** Validar a criação de uma nova tarefa no Jiraiya  
**Prioridade:** Alta  
**Rastreabilidade:** RF01 – O usuário deve poder criar uma nova tarefa informando título, descrição, prioridade e tipo.

**Pré-Condições:**  
- Usuário acessa o Jiraiya.
- O formulário "Nova Tarefa" está visível na parte superior da tela, contendo os campos "Título", "Descrição", "Prioridade" e "Tipo".

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Preencher o campo "Título" com o nome da tarefa             | O texto digitado aparece no campo                                      |
| Passo 2: Preencher o campo "Descrição" com detalhes da tarefa        | O texto digitado aparece no campo                                      |
| Passo 3: Selecionar a "Prioridade" desejada                          | Opções "Alta", "Média" e "Baixa" são exibidas e podem ser escolhidas   |
| Passo 4: Selecionar o "Tipo" desejado                                | Opções "Feature", "Bug" e "Melhoria" são exibidas e podem ser escolhidas|
| Passo 5: Clicar em "Adicionar ao Backlog"                            | A tarefa criada aparece na coluna "Backlog" do Kanban                  |

**Pós-Condições:**  
- Tarefa registrada e visível na coluna "Backlog" do Kanban.
- Status inicial definido como *Backlog*.

---

## CT02 – Editar Tarefa

**ID:** CT02  
**Título do cenário de teste:** Validar a edição de uma tarefa existente  
**Prioridade:** Alta  
**Rastreabilidade:** RF03 – O usuário deve poder editar tarefas existentes.

**Pré-Condições:**  
- Tarefa já cadastrada no Kanban.
- Usuário visualiza o card da tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar duas vezes no card da tarefa ou clicar em "✏️ Editar" no menu | Modal de edição da tarefa é exibido com os campos preenchidos          |
| Passo 2: Alterar o título, descrição, prioridade, status ou tipo     | Campos aceitam edição normalmente                                      |
| Passo 3: Clicar em "Salvar"                                          | Alterações são refletidas no card da tarefa no Kanban                  |

**Pós-Condições:**  
- Tarefa atualizada e visível no Kanban com as novas informações.

---

## CT03 – Excluir Tarefa

**ID:** CT03  
**Título do cenário de teste:** Validar a exclusão de uma tarefa  
**Prioridade:** Alta  
**Rastreabilidade:** RF03 – O usuário deve poder excluir tarefas existentes.

**Pré-Condições:**  
- Tarefa já cadastrada no Kanban.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no menu "⋮" do card da tarefa e selecionar "🗑️ Deletar" | Modal de confirmação de exclusão é exibido                             |
| Passo 2: Confirmar a exclusão clicando em "Sim, Excluir"             | Tarefa removida do Kanban                                              |

**Pós-Condições:**  
- Tarefa não está mais visível no Kanban.

---

## CT04 – Mover Tarefa entre Colunas

**ID:** CT04  
**Título do cenário de teste:** Validar movimentação de tarefa entre colunas do Kanban  
**Prioridade:** Alta  
**Rastreabilidade:** RF02 – O usuário deve poder mover tarefas entre colunas do Kanban.

**Pré-Condições:**  
- Tarefa cadastrada no Kanban.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Arrastar o card da tarefa de uma coluna para outra          | Card é movido para a nova coluna e status é atualizado                 |
| Passo 2: Soltar o card na coluna desejada                            | Tarefa permanece na nova coluna                                        |

**Pós-Condições:**  
- Status da tarefa atualizado conforme a coluna de destino.

---

## CT05 – Adicionar Comentário em uma Tarefa

**ID:** CT05  
**Título do cenário de teste:** Validar a adição de comentário (com e sem anexo) em uma tarefa  
**Prioridade:** Média  
**Rastreabilidade:** RF06 e RF07 – O modal deve permitir adicionar comentários e anexar arquivos.

**Pré-Condições:**  
- Usuário acessa o modal de detalhes de uma tarefa existente (duplo clique no card ou menu "Editar").
- Área de comentários está disponível no modal.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: No modal da tarefa, localizar a seção "Comentários"         | Campo de texto e botão "Adicionar" visíveis                            |
| Passo 2: Digitar um comentário e clicar em "Adicionar"               | Comentário aparece imediatamente na lista de comentários da tarefa      |
| Passo 3: Repetir o processo anexando um arquivo (imagem/vídeo)       | Comentário aparece com link ou preview do anexo                        |

**Pós-Condições:**  
- Comentário armazenado e visível na lista de comentários da tarefa.
- Anexo disponível para visualização local.

---

## CT06 – Editar Comentário

**ID:** CT06  
**Título do cenário de teste:** Validar a edição de um comentário em uma tarefa  
**Prioridade:** Média  
**Rastreabilidade:** RF06 – O modal deve permitir editar comentários.

**Pré-Condições:**  
- Comentário já cadastrado em uma tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no ícone de editar ao lado do comentário             | Modal de edição de comentário é exibido                                |
| Passo 2: Alterar o texto do comentário e clicar em "Salvar"          | Comentário atualizado na lista                                         |

**Pós-Condições:**  
- Comentário atualizado visível na tarefa.

---

## CT07 – Excluir Comentário

**ID:** CT07  
**Título do cenário de teste:** Validar a exclusão de um comentário em uma tarefa  
**Prioridade:** Média  
**Rastreabilidade:** RF06 – O modal deve permitir excluir comentários.

**Pré-Condições:**  
- Comentário já cadastrado em uma tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no ícone de excluir ao lado do comentário            | Comentário removido da lista                                           |

**Pós-Condições:**  
- Comentário não está mais visível na tarefa.

---

## CT08 – Adicionar Caso de Teste em uma Tarefa

**ID:** CT08  
**Título do cenário de teste:** Validar a adição de caso de teste em uma tarefa  
**Prioridade:** Alta  
**Rastreabilidade:** RF08 – O usuário deve poder adicionar casos de teste para cada tarefa.

**Pré-Condições:**  
- Usuário acessa o modal de detalhes da tarefa.
- Aba "Documentação" está disponível.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar na aba "Documentação" no modal da tarefa             | Aba exibida com formulário de novo caso de teste                       |
| Passo 2: Preencher a descrição do caso de teste                      | Texto digitado aparece no campo                                        |
| Passo 3: Clicar em "Adicionar Caso de Teste"                         | Caso de teste listado abaixo do formulário                             |

**Pós-Condições:**  
- Caso de teste armazenado e visível na aba "Documentação" da tarefa.

---

## CT09 – Editar Caso de Teste

**ID:** CT09  
**Título do cenário de teste:** Validar a edição de um caso de teste  
**Prioridade:** Média  
**Rastreabilidade:** RF08 – O usuário deve poder editar casos de teste.

**Pré-Condições:**  
- Caso de teste já cadastrado em uma tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no ícone de editar ao lado do caso de teste          | Modal de edição de caso de teste é exibido                             |
| Passo 2: Alterar a descrição e clicar em "Salvar"                    | Caso de teste atualizado na lista                                      |

**Pós-Condições:**  
- Caso de teste atualizado visível na tarefa.

---

## CT10 – Excluir Caso de Teste

**ID:** CT10  
**Título do cenário de teste:** Validar a exclusão de um caso de teste  
**Prioridade:** Média  
**Rastreabilidade:** RF08 – O usuário deve poder excluir casos de teste.

**Pré-Condições:**  
- Caso de teste já cadastrado em uma tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no ícone de excluir ao lado do caso de teste         | Caso de teste removido da lista                                        |

**Pós-Condições:**  
- Caso de teste não está mais visível na tarefa.

---

## CT11 – Criar Bug com Evidência

**ID:** CT11  
**Título do cenário de teste:** Validar a criação de um bug associado a uma tarefa com evidência  
**Prioridade:** Alta  
**Rastreabilidade:** RF10, RF11 e RF12 – O usuário deve poder adicionar bugs com título, descrição, prioridade, status e evidências.

**Pré-Condições:**  
- Usuário acessa o modal de detalhes da tarefa.
- Aba "Bugs" está disponível no modal.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: No modal da tarefa, clicar na aba "Bugs"                    | Aba exibida com lista de bugs (se houver) e formulário de novo bug     |
| Passo 2: Preencher título, descrição, prioridade e status do bug     | Dados inseridos corretamente nos campos correspondentes                |
| Passo 3: (Opcional) Clicar em "📎 Adicionar Evidências" e anexar arquivo(s) | Evidências carregadas e exibidas como preview                          |
| Passo 4: Clicar em "Adicionar Bug"                                   | Bug criado e listado na aba, exibindo todos os campos e evidências     |

**Pós-Condições:**  
- Bug armazenado e associado à tarefa.
- Evidência vinculada corretamente ao bug.

---

## CT12 – Editar Bug

**ID:** CT12  
**Título do cenário de teste:** Validar a edição de um bug  
**Prioridade:** Média  
**Rastreabilidade:** RF10, RF11 – O usuário deve poder editar bugs.

**Pré-Condições:**  
- Bug já cadastrado em uma tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no ícone de editar ao lado do bug                    | Modal de edição de bug é exibido                                       |
| Passo 2: Alterar os campos desejados e clicar em "Salvar"            | Bug atualizado na lista                                                |

**Pós-Condições:**  
- Bug atualizado visível na tarefa.

---

## CT13 – Excluir Bug

**ID:** CT13  
**Título do cenário de teste:** Validar a exclusão de um bug  
**Prioridade:** Média  
**Rastreabilidade:** RF10, RF11 – O usuário deve poder excluir bugs.

**Pré-Condições:**  
- Bug já cadastrado em uma tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no ícone de excluir ao lado do bug                   | Bug removido da lista                                                  |

**Pós-Condições:**  
- Bug não está mais visível na tarefa.

---

## CT14 – Adicionar Evidência a um Bug

**ID:** CT14  
**Título do cenário de teste:** Validar a adição de evidência a um bug  
**Prioridade:** Média  
**Rastreabilidade:** RF12 – O usuário deve poder anexar evidências a bugs.

**Pré-Condições:**  
- Bug já cadastrado em uma tarefa.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar em "📎 Adicionar Evidências" ao lado do bug          | Modal de evidências é exibido                                          |
| Passo 2: Selecionar arquivos de imagem ou vídeo                      | Arquivos carregados e exibidos como preview                            |
| Passo 3: Clicar em "Salvar Evidências"                               | Evidências anexadas ao bug                                             |

**Pós-Condições:**  
- Evidências visíveis e associadas ao bug.

---

## CT15 – Visualizar Dashboard

**ID:** CT15  
**Título do cenário de teste:** Validar a visualização do dashboard de métricas  
**Prioridade:** Média  
**Rastreabilidade:** RF13, RF14 – O sistema deve exibir dashboard com métricas e burndown.

**Pré-Condições:**  
- Tarefas, bugs e casos de teste cadastrados no sistema.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no botão "📊 Dashboard" no topo da tela              | Modal do dashboard é exibido                                           |
| Passo 2: Visualizar métricas de casos executados, bugs e tarefas     | Métricas exibidas corretamente                                         |
| Passo 3: Visualizar gráfico burndown                                 | Gráfico exibido com dados atualizados                                  |

**Pós-Condições:**  
- Usuário visualiza informações de progresso e qualidade do projeto.

---

## CT16 – Definir Data de Fim da Sprint

**ID:** CT16  
**Título do cenário de teste:** Validar definição da data de fim da sprint  
**Prioridade:** Média  
**Rastreabilidade:** RF15, RF16 – O usuário deve poder definir a data de fim da sprint e visualizar contagem regressiva.

**Pré-Condições:**  
- Campo de data de fim da sprint disponível no topo da tela.

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Selecionar uma data no campo "Fim da sprint"                | Data selecionada aparece no campo                                      |
| Passo 2: Clicar em "Definir"                                         | Contagem regressiva de dias é exibida ao lado do campo                 |

**Pós-Condições:**  
- Data de fim da sprint definida e contagem regressiva visível.

---

## CT17 – Visualizar Modal de Boas-Vindas

**ID:** CT17  
**Título do cenário de teste:** Validar exibição do modal de boas-vindas na primeira visita  
**Prioridade:** Baixa  
**Rastreabilidade:** RF18 – O sistema deve exibir modal de boas-vindas na primeira visita.

**Pré-Condições:**  
- Usuário acessa o sistema pela primeira vez (sem dados salvos/localStorage).

**Passos:**

| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Acessar o sistema pela primeira vez                         | Modal de boas-vindas é exibido                                         |
| Passo 2: Clicar em "Começar"                                         | Modal é fechado e usuário acessa o sistema normalmente                 |

**Pós-Condições:**  
- Modal de boas-vindas não é exibido novamente até limpar os dados do navegador.

---

## Casos de Teste Não-Funcionais

### CT-NF01 – Performance (Kanban com múltiplas tarefas)

**ID:** CT-NF01  
**Título do cenário de teste:** Validar performance do Kanban com 100+ tarefas  
**Prioridade:** Alta  
**Rastreabilidade:** Requisito Não Funcional – O sistema deve manter fluidez em operações com muitas tarefas.

**Pré-Condições:**  
- Usuário possui mais de 100 tarefas registradas no Kanban.

**Passos:**

| Ação                                          | Resultado Esperado                                  |
|-----------------------------------------------|----------------------------------------------------|
| Passo 1: Arrastar tarefa entre colunas        | Movimentação ocorre sem travamentos perceptíveis    |
| Passo 2: Rolagem no quadro Kanban             | Resposta imediata e fluida                          |

**Pós-Condições:**  
- Sistema mantém estabilidade e usabilidade mesmo em cenários de carga alta.

---

### CT-NF02 – Responsividade

**ID:** CT-NF02  
**Título do cenário de teste:** Validar responsividade do sistema em diferentes dispositivos  
**Prioridade:** Média  
**Rastreabilidade:** RF19 – O sistema deve ser responsivo para desktop e mobile.

**Pré-Condições:**  
- Acesso à aplicação via diferentes resoluções (1920x1080, 1024x768, 360x640).

**Passos:**

| Ação                                  | Resultado Esperado                                  |
|---------------------------------------|----------------------------------------------------|
| Passo 1: Abrir sistema em desktop     | Layout exibido corretamente com todas as colunas Kanban visíveis |
| Passo 2: Abrir sistema em tablet      | Layout adaptado, preservando usabilidade           |
| Passo 3: Abrir sistema em mobile      | Layout responsivo, colunas Kanban acessíveis via scroll horizontal |

**Pós-Condições:**  
- Sistema acessível e usável em qualquer dispositivo.

---

📌 **Fonte:** Material adaptado a partir do curso *Modelagem, Documentação e Execução de Testes* com Júlio de Lima – [juliodelima.com.br](https://juliodelima.com.br)