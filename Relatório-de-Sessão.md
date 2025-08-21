# Relatório de Sessão  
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

## Defeitos Evidencia: [(Vídeo)](https://jam.dev/c/636830be-fcd3-4511-b34f-b2fc73545707)
- O `button.menu-trigger` (3 pontinhos) não está apresentando o comportamento esperado em sistemas modernos, que consiste em fechar automaticamente ao clicar fora.

Evidencia: [(Vídeo)](https://jam.dev/c/636830be-fcd3-4511-b34f-b2fc73545707)  

## Perguntas
- É esperado que o menu rápido continue aberto mesmo quando clico fora dele?  
