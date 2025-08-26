# Relatório de Sessão do Teste Exploratório - [TE01] 
[Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)
](https://www.satisfice.com/download/session-based-test-management)  

## Informações da Sessão
|ID| Data e Hora do Início | Nome do Testador | Módulo                  |
|-----|-----------------------|------------------|-------------------------|
|TE01| 21 de Agosto de 2025  | Neto Accioly     | Menu rápido da Tarefa   |

## Test Charter
- **Explore:** a funcionalidade do menu rápido da tarefa  
- **Com:** diferentes sequências de ações  
- **Para descobrir:** se todas as funções estão funcionando corretamente e se a aplicação está de acordo com os princípios de usabilidade  

## Tamanho da Sessão
- **Duração:** 5 minutos  

## Notas
- **(I)** Consegui acessar o menu rápido da tarefa com um clique nos 3 pontinhos e visualizar as opções editar e deletar. Também consegui acessar a modal após clicar na opção editar e, voltando para o menu rápido, visualizar a modal de aviso do delete após clicar na opção deletar.  
- **(I)** Fiz um segundo teste pensando em usabilidade e percebi que quando clico nos 3 pontinhos e logo em seguida clico fora ele não fecha a aba de menu rápido da tarefa, obrigando o usuário a clicar novamente nos 3 pontinhos.  
- **(R)** Em relação à usabilidade, isso pode causar confusão: o usuário pode achar que a interface está travada, pois o comportamento esperado em sistemas modernos é que o menu feche automaticamente ao clicar fora. Em relação à acessibilidade, pessoas com limitações motoras podem ter mais dificuldade para fechar o menu manualmente, prejudicando a experiência inclusiva.  

> (*) Podem ser **(I)**nformações ou **(R)**iscos.  

## Defeitos
Evidencia: [(Vídeo)](https://jam.dev/c/636830be-fcd3-4511-b34f-b2fc73545707)
- O `button.menu-trigger` (3 pontinhos) não está apresentando o comportamento esperado em sistemas modernos, que consiste em fechar automaticamente ao clicar fora.  

## Perguntas
- É esperado que o menu rápido continue aberto mesmo quando clico fora dele?  


----

# Relatório de Sessão do Teste Exploratório - [TE02] 
[Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)
](https://www.satisfice.com/download/session-based-test-management)  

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

## Comportamentos inconsistentes
- **Descrição:** O layout do Kanban não se adapta corretamente em dispositivos mobile/tablet, quebrando as colunas e deslocando-as para o final da página.
- **Tipo de comportamento:** Defeito  
- **Evidência:** [Vídeos](https://jam.dev/c/79753bdc-4935-4ad4-933b-23eb31c072aa)  
- **Sugestão de Ajuste:**  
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

# Relatório de Sessão do Teste Exploratório - [TE03] 
[Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)
](https://www.satisfice.com/download/session-based-test-management)  

---

## Informações da Sessão
| ID    | Data e Hora do Início | Nome do Testador | Módulo                          |
|-------|------------------------|------------------|---------------------------------|
| PM02  | 26 de Agosto de 2025   | Neto Accioly     | Kanban do Jiraiya – Acessibilidade |

---

## Test Charter
- **Explore:** a acessibilidade dos elementos da interface relacionados a botões e formulários  
- **Com:** ferramenta **axe accessibility** e inspeção manual  
- **Para descobrir:** se todos os elementos interativos possuem nomes acessíveis que auxiliem usuários de leitores de tela  

---

## Tamanho da Sessão
- **Duração:** 20 minutos  

---

## Notas
- **(I)** O formulário de tarefas apresenta opções de prioridade funcionais (Alta, Média, Baixa).  
- **(R)** O campo `select` de prioridade (`id="taskPriority"`) não possui nome acessível.  
- **(R)** O botão `video-annotations-button` não contém texto visível nem atributos alternativos (`aria-label`, `title` etc.).  
- **(R)** O botão `video-blur-button` também não possui texto visível nem atributos alternativos.  
- **(R)** Esses elementos, sem nomes acessíveis, dificultam a navegação e compreensão por leitores de tela, ferindo critérios de acessibilidade da WCAG 2.1 (SC 1.1.1 e 4.1.2).  

> (*) Podem ser **(I)**nformações ou **(R)**iscos.  

---

## Comportamentos inconsistentes
### Inconsistência – Select sem nome acessível
- **Descrição:** O campo `select` de prioridade não possui nome acessível. 
- **Tipo de comportamento:** Melhoria
- **Evidência:[Vídeo](https://jam.dev/c/eb1e707a-2f07-4980-b5f3-a9f55c179e4e)** Relatório do **axe accessibility** → *"Ensure select element has an accessible name"*.  
- **Sugestão de ajuste:**  
  - Adicionar `<label>` associado ao `id` do select.  
  - Alternativamente, incluir `aria-label` ou `aria-labelledby`.  

---

### Inconsistência 2 – Botão `video-annotations-button` sem texto acessível
- **Descrição:** O botão `video-annotations-button` não possui texto ou rótulo para leitores de tela.
- **Tipo de comportamento:** Melhoria  
- **Evidência:[Vídeo](https://jam.dev/c/eb1e707a-2f07-4980-b5f3-a9f55c179e4e)** Relatório do **axe accessibility** → *"Ensure buttons have discernible text"*.  
- **Sugestão de Ajuste:**  
  - Incluir texto interno descritivo.  
    ```html
    <button type="button" data-testid="video-annotations-button">
      Anotações de Vídeo
    </button>
    ```
  - Caso não seja possível texto visível, usar `aria-label="Anotações de vídeo"`.  

---

### Inconsistência 3 – Botão `video-blur-button` sem texto acessível
- **Descrição:** O botão `video-blur-button` não possui texto ou rótulo para leitores de tela.
- **Tipo de comportamento:** Melhoria  
- **Evidência:[Vídeo](https://jam.dev/c/eb1e707a-2f07-4980-b5f3-a9f55c179e4e)** Relatório do **axe accessibility** → *"Ensure buttons have discernible text"*.  
- **Sugestão de Ajuste:**  
  - Incluir texto interno descritivo.  
    ```html
    <button type="button" data-testid="video-blur-button">
      Desfocar Vídeo
    </button>
    ```
  - Alternativamente, usar `aria-label="Desfocar vídeo"`.  

---

## Benefícios Esperados
- Melhor experiência para usuários de leitores de tela.  
- Conformidade com diretrizes **WCAG 2.1** (Success Criterion 1.1.1, 1.3.1 e 4.1.2).  
- Inclusão digital e maior aderência a requisitos legais e boas práticas de acessibilidade.  

---

## Perguntas
- Existe uma diretriz interna para garantir **texto acessível em todos os botões**?  
- Há padronização para o uso de `label` e `aria-label` nos formulários?  
- O time já avalia acessibilidade como parte das **definições de pronto (DoD)** nas entregas?  
