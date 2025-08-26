# Proposta de Melhoria - [PM01] 
[Formato de documentação inspirada no artigo de John Bach sobre Session-Based Test Management (2001)](https://www.satisfice.com/download/session-based-test-management)  

---

## Informações da Sessão
| ID    | Data e Hora do Início | Nome do Testador | Módulo                  |
|-------|------------------------|------------------|-------------------------|
| PM01 | 26 de Agosto de 2025   | Neto Accioly     | Kanban do Jiraiya – Responsividade |

---

## Test Charter
- **Explore:** o comportamento do layout do Kanban do Jiraiya em diferentes dispositivos  
- **Com:** acessos via mobile e tablet  
- **Para descobrir:** se a aplicação mantém consistência visual, usabilidade e responsividade em diferentes tamanhos de tela  

---

## Tamanho da Sessão
- **Duração:** 10 minutos  

---

## Notas
- **(I)** Ao acessar o Jiraiya em desktop, as colunas do Kanban são exibidas corretamente e de forma organizada.  
- **(I)** A aplicação é responsiva em alguns pontos, como menus e modais, que se ajustam ao tamanho da tela.  
- **(R)** Em dispositivos mobile e tablets, as colunas do Kanban são quebradas e deslocadas para o final da página, prejudicando a navegação.  
- **(R)** Esse comportamento compromete a usabilidade: o usuário precisa rolar excessivamente a tela, o que pode causar sensação de lentidão e desorganização.  
- **(R)** Do ponto de vista da experiência do usuário, a navegação mobile fica abaixo do esperado em sistemas modernos.  

> (*) Podem ser **(I)**nformações ou **(R)**iscos.  

---

## Defeitos / Proposta de Melhoria
- **Descrição:** O layout do Kanban não se adapta corretamente em dispositivos mobile/tablet, quebrando as colunas e deslocando-as para o final da página.  
- **Evidência:** [Vídeos](https://jam.dev/c/79753bdc-4935-4ad4-933b-23eb31c072aa)  
- **Sugestão de Melhoria:**  
  Implementar um layout responsivo para o Kanban, garantindo que as colunas sejam exibidas corretamente em telas menores.  
  - Alternativa 1: Aplicar **scroll horizontal**.  
  - Alternativa 2: Adaptar a visualização em formato de lista vertical.  

- **Benefícios Esperados:**  
  - Melhor usabilidade em dispositivos móveis.  
  - Maior aderência a padrões modernos de design responsivo.  
  - Inclusão de usuários que utilizam o sistema fora do desktop.  

---

## Perguntas
- O comportamento atual em mobile/tablet foi previsto como escopo inicial do sistema?  
- Existe intenção de oferecer suporte completo à experiência mobile ou a prioridade é desktop-first?  


----

# Proposta de Melhoria - [PM02]
[Formato de documentação inspirada no artigo de John Bach sobre Session-Based Test Management (2001)](https://www.satisfice.com/download/session-based-test-management)  

---

## Informações da Sessão
| ID    | Data e Hora do Início | Nome do Testador | Módulo                          |
|-------|------------------------|------------------|---------------------------------|
| PM02  | 26 de Agosto de 2025   | Neto Accioly     | Kanban do Jiraiya – Acessibilidade |

---

## Test Charter
- **Explore:** a acessibilidade dos elementos do formulário de criação/edição de tarefas  
- **Com:** ferramentas automáticas (axe accessibility) e inspeção manual com atributos semânticos  
- **Para descobrir:** se os campos possuem nomes acessíveis que auxiliem usuários de leitores de tela  

---

## Tamanho da Sessão
- **Duração:** 15 minutos  

---

## Notas
- **(I)** O campo `select` de prioridade é renderizado corretamente e permite a seleção entre as opções *Alta*, *Média* e *Baixa*.  
- **(R)** O elemento `select` (`id="taskPriority"`) não possui um nome acessível: não há `<label>` associado nem atributos `aria-label` ou `aria-labelledby`.  
- **(R)** Usuários de leitores de tela não recebem contexto sobre o que esse campo representa, comprometendo a usabilidade e a conformidade com diretrizes de acessibilidade (WCAG 2.1).  

> (*) Podem ser **(I)**nformações ou **(R)**iscos.  

---

## Defeitos / Proposta de Melhoria
- **Descrição:** O campo `select` de prioridade não possui nome acessível, dificultando a identificação por tecnologias assistivas.  
- **Evidência:** Relatório do **axe accessibility** retornando o alerta:  
  > *"Ensure select element has an accessible name"*  
- **Sugestão de Melhoria:**  
  Associar um nome acessível ao campo `select`, utilizando uma das abordagens:  
  - **Alternativa 1 (recomendada):** incluir um `<label>` explícito vinculado ao `id` do `select`.  
    ```html
    <label for="taskPriority">Prioridade da tarefa</label>
    <select id="taskPriority" required>
      <option value="Alta">Alta</option>
      <option value="Média" selected>Média</option>
      <option value="Baixa">Baixa</option>
    </select>
    ```
  - **Alternativa 2:** utilizar atributo `aria-label="Prioridade da tarefa"`.  
  - **Alternativa 3:** utilizar `aria-labelledby` apontando para outro elemento que contenha a descrição.  

- **Benefícios Esperados:**  
  - Melhor suporte a leitores de tela.  
  - Conformidade com diretrizes **WCAG 2.1** (Success Criterion 1.3.1 e 4.1.2).  
  - Inclusão de pessoas com deficiência visual, garantindo acessibilidade e usabilidade universal.  

---

## Perguntas
- Existe alguma padronização interna definida para garantir nomes acessíveis em elementos de formulário?  
- O time de desenvolvimento está considerando a **acessibilidade digital** como parte do escopo principal da aplicação ou apenas como melhoria incremental?  

