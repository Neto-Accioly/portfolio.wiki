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

## CT02 – Adicionar Comentário em uma Tarefa

**ID:** CT02  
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

## CT03 – Criar Bug com Evidência

**ID:** CT03  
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

📌 **Fonte:** Material adaptado a partir do curso *Modelagem, Documentação e Execução de Testes* com Júlio de Lima –