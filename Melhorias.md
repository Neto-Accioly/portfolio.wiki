# Proposta de Melhoria  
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
