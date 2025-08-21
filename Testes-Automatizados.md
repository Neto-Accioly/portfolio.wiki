# Funcionalidade: Kanban do Jiraiya - Gerenciamento de Tarefas

**Rastreabilidade:** Automação de Testes (Cypress) - [AT01] - [REQ-002]  
**Evidência:** [Vídeo da execução do teste automatizado.](https://jam.dev/c/29ab5f22-d5d7-4bd9-8d4d-df01b1733f4b)📩

---

## Contexto
```gherkin
Dado que o usuário acessa o sistema Jiraiya pela primeira vez
E o modal de boas-vindas é exibido
Quando o usuário clica em "Começar a usar o Jiraiya"
Então o modal de boas-vindas deve ser fechado
```
## Cenário: CT01 - Criar nova tarefa no Kanban

```gherkin
Dado que o formulário "Nova Tarefa" está visível
E os campos "Título", "Descrição" e "Prioridade" estão disponíveis
Quando o usuário preenche o título com "Tarefa de teste <timestamp>"
E o usuário preenche a descrição com "Detalhes da tarefa de teste automatizado"
E o usuário seleciona a prioridade "Alta"
E o usuário clica no botão "Adicionar ao Backlog"
Então a nova tarefa deve aparecer no Backlog
E a tarefa deve ter status "Backlog"
E a prioridade da tarefa deve ser "Alta"
E a tarefa deve possuir um identificador único no formato "JRY-0001"
```

## Cenário: CT01.1 - Editar tipo da tarefa criada

```gherkin
Dado que uma tarefa recém-criada está no Backlog
Quando o usuário abre o modal de edição da tarefa
Então as opções de tipo devem incluir "🚀 Feature", "🐛 Bug" e "⚡ Melhoria"
Quando o usuário seleciona o tipo "Melhoria"
E salva a alteração
Então o tipo da tarefa deve ser exibido como "Melhoria"
E o status da tarefa deve permanecer "Backlog"
```

