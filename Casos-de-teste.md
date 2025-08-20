# Casos de Teste – Projeto Jiraiya

Baseado na ISO-29119-3.  

---

## CT01 – Criar Tarefa no Jiraya

**ID:** CT01  
**Título:** Validar a criação de uma nova tarefa no Jiraya
**Prioridade:** Alta  
**Rastreabilidade:** RF01 – O usuário deve poder criar uma nova tarefa informando título, descrição, prioridade e tipo.  

**Pré-Condições:**  
- Usuário acessa o Jiraya.  
- Os campos " Título", "descrição", "tipo" e "prioridade" estão disponíveis para criação de uma tarefa.  

**Passos:**  
| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar no campo "Título", preenchendo com o título da tarefa | A informação inserida está visível                                     |
| Passo 2: Clicar no campo "Descrição", preenchendo o campo com a informação | A informação inserida está visível                                |
| Passo 3: Clicar no campo "Prioridade"                                | São exibidas as opções "Baixa, Média e Alta" para escolha              |
| Passo 4: Clicar em "Adicionar ao Backlog"                            | A tarefa criada é exibida na coluna "Backlog"                          |
       

**Pós-Condições:**  
- Tarefa registrada e visível no Kanban.  
- Status inicial definido como *Backlog*.  

---

## CT02 – Adicionar Comentário em uma Tarefa

**ID:** CT02  
**Título:** Validar a adição de comentário (com e sem anexo) em uma tarefa  
**Prioridade:** Média  
**Rastreabilidade:** RF06 e RF07 – O modal deve permitir adicionar comentários e anexar arquivos.  

**Pré-Condições:**  
- Usuário acessa o modal de detalhes de uma tarefa existente.  
- Área de comentários está disponível.  

**Passos:**  
| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Clicar na tarefa, abrindo o modal de detalhes                  | Modal exibido com campo de comentários visível                          |
| Passo 2: Inserir texto no campo de comentário e clicar em "Adicionar"| Comentário listado imediatamente acima do campo comentários da tarefa                     |
| Passo 3: Repetir processo anexando imagem/vídeo junto ao comentário  | Comentário exibido com link/preview para o arquivo anexo               |

**Pós-Condições:**  
- Comentário armazenado e visível na lista de comentários da tarefa.  
- Anexo disponível apenas para visualização local.  

---

## CT03 – Criar Bug com Evidência

**ID:** CT03  
**Título:** Validar a criação de um bug associado a uma tarefa com evidência  
**Prioridade:** Alta  
**Rastreabilidade:** RF10, RF11 e RF12 – O usuário deve poder adicionar bugs com título, descrição, prioridade, status e evidências.  

**Pré-Condições:**  
- Usuário acessa o modal de detalhes da tarefa.  
- Aba de *Bugs* está disponível.  

**Passos:**  
| Ação                                                                 | Resultado Esperado                                                     |
|----------------------------------------------------------------------|------------------------------------------------------------------------|
| Passo 1: Acessar aba *Bugs* dentro do modal de uma tarefa            | Aba exibida com lista de bugs (quando houver)                         |
| Passo 2: Clicar em "Adicionar Bug"                                   | Formulário de novo bug exibido                                         |
| Passo 3: Preencher título, descrição, prioridade e status            | Dados inseridos corretamente                                           |
| Passo 4: Anexar evidência (imagem ou vídeo)                          | Evidência carregada com sucesso e exibida como preview                 |
| Passo 5: Clicar em "Salvar"                                          | Bug criado e listado na aba, exibindo todos os campos e a evidência    |

**Pós-Condições:**  
- Bug armazenado e associado à tarefa.  
- Evidência vinculada corretamente ao bug.  

---

## Casos de Teste Não-Funcionais

### CT-NF01 – Performance (Kanban com múltiplas tarefas)
**ID:** CT-NF01  
**Título:** Validar performance do Kanban com 100+ tarefas  
**Prioridade:** Alta  
**Rastreabilidade:** Requisito Não Funcional – O sistema deve manter fluidez em operações com muitas tarefas.  

**Pré-Condições:**  
- Usuário com mais de 100 tarefas registradas no Kanban.  

**Passos:**  
| Ação                                          | Resultado Esperado                                  |
|-----------------------------------------------|----------------------------------------------------|
| Passo 1: Arrastar tarefa entre colunas        | Movimentação sem travamentos perceptíveis          |
| Passo 2: Rolagem no quadro Kanban             | Resposta imediata e fluida                         |

**Pós-Condições:**  
- Sistema mantém estabilidade e usabilidade mesmo em cenários de carga alta.  

---

### CT-NF02 – Responsividade
**ID:** CT-NF02  
**Título:** Validar responsividade do sistema em diferentes dispositivos  
**Prioridade:** Média  
**Rastreabilidade:** RF19 – O sistema deve ser responsivo para desktop e mobile.  

**Pré-Condições:**  
- Acesso à aplicação via diferentes resoluções (1920x1080, 1024x768, 360x640).  

**Passos:**  
| Ação                                  | Resultado Esperado                                  |
|---------------------------------------|----------------------------------------------------|
| Passo 1: Abrir sistema em desktop     | Layout exibido corretamente com colunas Kanban visíveis |
| Passo 2: Abrir sistema em tablet      | Layout adaptado, preservando usabilidade           |
| Passo 3: Abrir sistema em mobile      | Layout responsivo, colunas Kanban acessíveis via scroll |

**Pós-Condições:**  
- Sistema acessível e usável em qualquer dispositivo.  

---

📌 **Fonte:** Material adaptado a partir do curso *Modelagem, Documentação e Execução de Testes* com Júlio de Lima – [juliodelima.com.br](https://juliodelima.com.br)  
