# Defeito (DEF-001)

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

| Campo                | Descrição                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------|
| **ID**               | DEF-001                                                                                       |
| **Título**           | Menu rápido da tarefa não fecha ao clicar fora do botão menu-trigger                                    |
| **Testador**         | Neto Accioly                                                                                  |
| **Data e Hora**      | 21/08/2025 21:32                                                                              |
| **Resultado Esperado** | Ao clicar fora do menu rápido da tarefa (.menu-trigger), o menu deveria ser fechado automaticamente. |
| **Resultado Atual**  | O menu rápido da tarefa permanece aberto mesmo após clicar fora do botão, obrigando o usuário a clicar novamente no botão para fechar. |
| **Evidências**       | [[Vídeo]](https://jam.dev/c/636830be-fcd3-4511-b34f-b2fc73545707)                                              |
| **Prioridade**       | Alta                                                                                         |
| **Severidade**       | Média                                                                                         |
| **Informações sobre o Software** | Versão: 1.0.0<br>Ambiente: Chrome Versão 139.0.7258.128 (Versão oficial) 64 bits, Windows 11                                 |
| **Rastreabilidade**  | [[TE01] - Testes Exploratórios](https://github.com/Neto-Accioly/portfolio/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-(Testes-Explorat%C3%B3rios)) <br> [[CT02] – Editar Tarefa](https://github.com/Neto-Accioly/portfolio/wiki/Casos-de-teste) <br> [[REQ-003] –  Funcionalidade: Edição de Tarefas](https://github.com/Neto-Accioly/portfolio/wiki#requisitos)                   |
| **Status**           | Aberto                                                                                        |

---

# Defeito (DEF-002)

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

| Campo                | Descrição                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------|
| **ID**               | DEF-002                                                                                       |
| **Título**           | Layout do Kanban quebra em dispositivos mobile/tablet, deslocando colunas para o final da página |
| **Testador**         | Neto Accioly                                                                                  |
| **Data e Hora**      | 26/08/2025 10:15                                                                              |
| **Resultado Esperado** | O layout do Kanban deve se ajustar de forma responsiva, exibindo as colunas de forma organizada em dispositivos mobile e tablet. |
| **Resultado Atual**  | Em mobile/tablet, as colunas do Kanban quebram e são deslocadas para o final da página, obrigando o usuário a rolar excessivamente para visualizar as tarefas. |
| **Evidências**       | [[Vídeo]](https://jam.dev/c/79753bdc-4935-4ad4-933b-23eb31c072aa)                                              |
| **Prioridade**       | Media                                                                                          |
| **Severidade**       | Baixa                                                                                         |
| **Informações sobre o Software** | Versão: 1.0.0<br>Ambiente: Chrome Versão 139.0.7258.128 (Versão oficial) 64 bits, Android 14 / iOS 17                                |
| **Rastreabilidade**  | [[TE02] - Teste Exploratórios (Responsividade)](https://github.com/Neto-Accioly/portfolio/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-(Testes-Explorat%C3%B3rios)) <br> [[CT19] – Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki/Casos-de-teste#ct19--responsividade-e-acessibilidade) <br> [[REQ-018] — Funcionalidade: Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki#requisitos) |
| **Status**           | Aberto                                                                                        |

---

# Defeito (DEF-003)

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

| Campo                | Descrição                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------|
| **ID**               | DEF-003                                                                                       |
| **Título**           | Campo Select de prioridade sem nome acessível para leitores de tela                            |
| **Testador**         | Neto Accioly                                                                                  |
| **Data e Hora**      | 26/08/2025 14:20                                                                              |
| **Resultado Esperado** | O campo Select deve possuir um nome acessível (via `<label>`, `aria-label` ou `aria-labelledby`) para que leitores de tela possam informar o contexto ao usuário. |
| **Resultado Atual**  | O campo Select de prioridade (`id="taskPriority"`) não possui rótulo associado nem atributos alternativos, impedindo que tecnologias assistivas identifiquem sua função. |
| **Evidências**       | [[Vídeo]](https://jam.dev/c/eb1e707a-2f07-4980-b5f3-a9f55c179e4e) Relatório do **axe accessibility**: *"Ensure select element has an accessible name"* |
| **Prioridade**       | Baixa                                                                                          |
| **Severidade**       | Baixa                                                                                          |
| **Informações sobre o Software** | Versão: 1.0.0<br>Ambiente: Chrome Versão 139.0.7258.128 (Versão oficial) 64 bits, Windows 11                                |
| **Rastreabilidade**  | [[TE03] - Teste Exploratórios (Acessibilidade)](https://github.com/Neto-Accioly/portfolio/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-(Testes-Explorat%C3%B3rios)) <br> [[CT19] – Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki/Casos-de-teste#ct19--responsividade-e-acessibilidade) <br> [[REQ-018] – Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki#requisitos) |
| **Status**           | Aberto                                                                                        |

---

# Defeito (DEF-004)

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

| Campo                | Descrição                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------|
| **ID**               | DEF-004                                                                                       |
| **Título**           | Botão `video-annotations-button` sem texto acessível                                           |
| **Testador**         | Neto Accioly                                                                                  |
| **Data e Hora**      | 26/08/2025 14:22                                                                              |
| **Resultado Esperado** | O botão deve possuir texto visível ou atributo alternativo (`aria-label`, `title`, `aria-labelledby`) que descreva sua função. |
| **Resultado Atual**  | O botão `video-annotations-button` não possui texto interno nem atributos de acessibilidade, ficando sem contexto para leitores de tela. |
| **Evidências**       | [[Vídeo]](https://jam.dev/c/eb1e707a-2f07-4980-b5f3-a9f55c179e4e) Relatório do **axe accessibility**: *"Ensure buttons have discernible text"* |
| **Prioridade**       | Baixa                                                                                          |
| **Severidade**       | Baixa                                                                                          |
| **Informações sobre o Software** | Versão: 1.0.0<br>Ambiente: Chrome Versão 139.0.7258.128 (Versão oficial) 64 bits, Windows 11                                |
| **Rastreabilidade**  | [[TE03] - Teste Exploratórios (Acessibilidade)](https://github.com/Neto-Accioly/portfolio/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-(Testes-Explorat%C3%B3rios)) <br> [[CT19] – Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki/Casos-de-teste#ct19--responsividade-e-acessibilidade) <br> [[REQ-018] – Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki#requisitos) |
| **Status**           | Aberto                                                                                        |

---

# Defeito (DEF-005)

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

| Campo                | Descrição                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------|
| **ID**               | DEF-005                                                                                       |
| **Título**           | Botão `video-blur-button` sem texto acessível                                                  |
| **Testador**         | Neto Accioly                                                                                  |
| **Data e Hora**      | 26/08/2025 14:24                                                                              |
| **Resultado Esperado** | O botão deve possuir texto visível ou atributo alternativo (`aria-label`, `title`, `aria-labelledby`) que descreva sua função. |
| **Resultado Atual**  | O botão `video-blur-button` não possui texto interno nem atributos de acessibilidade, ficando sem contexto para leitores de tela. |
| **Evidências**       | [[Vídeo]](https://jam.dev/c/eb1e707a-2f07-4980-b5f3-a9f55c179e4e) Relatório do **axe accessibility**: *"Ensure buttons have discernible text"* |
| **Prioridade**       | Baixa                                                                                          |
| **Severidade**       | Baixa                                                                                          |
| **Informações sobre o Software** | Versão: 1.0.0<br>Ambiente: Chrome Versão 139.0.7258.128 (Versão oficial) 64 bits, Windows 11                                |
| **Rastreabilidade**  | [[TE03] - Teste Exploratórios (Acessibilidade)](https://github.com/Neto-Accioly/portfolio/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-(Testes-Explorat%C3%B3rios)) <br> [[CT19] – Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki/Casos-de-teste#ct19--responsividade-e-acessibilidade) <br> [[REQ-018] – Responsividade e Acessibilidade](https://github.com/Neto-Accioly/portfolio/wiki#requisitos) |
| **Status**           | Aberto                                                                                        |

---

# Defeito (DEF-006)

Baseado na ISO-29119-3 e em ferramentas de gestão de defeitos.

| Campo                | Descrição                                                                                      |
|----------------------|------------------------------------------------------------------------------------------------|
| **ID**               | DEF-006                                                                                        |
| **Título**           | Gargalos de performance causados por JavaScript pesado e recursos não otimizados                |
| **Testador**         | Neto Accioly                                                                                   |
| **Data e Hora**      | 26/08/2025 15:10                                                                               |
| **Resultado Esperado** | A aplicação deve carregar em tempo otimizado, com baixa execução de JS, uso de HTTP/2, compressão e cache eficiente para melhorar a experiência do usuário. |
| **Resultado Atual**  | Foram identificados **1,5s de execução JavaScript**, **8 long tasks**, arquivos **JS/CSS não minificados (~2,8MB)**, ausência de **HTTP/2**, falta de **text compression (95KiB)** e cache ineficiente. Isso gera bloqueios na thread principal e navegação mais lenta. |
| **Evidências**       | [[Vídeo]](https://jam.dev/c/8b455c44-3564-4329-9bc2-0eb67b7d2a5e) <br> Relatório Lighthouse (exporte em HTML/PDF) |
| **Prioridade**       | Média                                                                                           |
| **Severidade**       | Média                                                                                           |
| **Informações sobre o Software** | Versão: 1.0.0<br>Ambiente: Chrome Versão 139.0.7258.128 (Versão oficial) 64 bits, Windows 11 |
| **Rastreabilidade**  | [[TE04] - Teste Exploratórios (Performance)](https://github.com/Neto-Accioly/portfolio/wiki/Relat%C3%B3rio-de-Sess%C3%A3o-(Testes-Explorat%C3%B3rios)) <br> [[CT20] – Performance em Desktop](https://github.com/Neto-Accioly/portfolio/wiki/Casos-de-teste#ct20--performance-em-desktop) <br> [[RNF-006] – Requisitos Não Funcionais (Performance)](https://github.com/Neto-Accioly/portfolio/wiki#2-requisitos-n%C3%A3o-funcionais) |
| **Status**           | Aberto                                                                                         |

