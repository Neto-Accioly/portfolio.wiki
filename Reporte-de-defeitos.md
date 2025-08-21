# Defeito (DEF-001)

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

| Campo                | Descrição                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------|
| **ID**               | DEF-001                                                                                       |
| **Título**           | Menu lateral não fecha ao clicar fora do botão menu-trigger                                    |
| **Testador**         | Neto Accioly                                                                                  |
| **Data e Hora**      | 21/08/2025 21:32                                                                              |
| **Resultado Esperado** | Ao clicar fora do menu aberto pelo botão `.menu-trigger`, o menu deveria ser fechado automaticamente. |
| **Resultado Atual**  | O menu permanece aberto mesmo após clicar fora do botão, obrigando o usuário a clicar novamente no botão para fechar. |
| **Evidências**       | [(anexos/print_menu_bug.png)](https://www.notion.so/DEF-001-256ec270496d805b9bd1dccdeec4c775?source=copy_link)                                              |
| **Prioridade**       | Média                                                                                         |
| **Severidade**       | Baixa                                                                                         |
| **Informações sobre o Software** | Versão: 1.0.0<br>Ambiente: Chrome Versão 139.0.7258.128 (Versão oficial) 64 bits, Windows 11                                 |
| **Rastreabilidade**  | CT04 – Mover Tarefa entre Colunas<br>REQ-002 – Kanban com Drag & Drop e WIP                   |
| **Status**           | Aberto                                                                                        |
