# BudgetInteligente

## Apresentando o Projeto
1. Acesse o link: 
`[https://youtu.be/jMcUg0x2Zd0]`.


Aplicação web Low-Code desenvolvida em **OutSystems Reactive** para gestão financeira, controle de lançamentos a pagar e a receber, acompanhamento de contas/reservas e automação inteligente de alertas e recomendações.

## Problema e Solução
O controle financeiro baseado em planilhas manuais, anotações dispersas e consultas isoladas entre contas dificulta a visualização rápida do saldo real, atrasa a baixa de pendências e impede decisões preventivas quando há risco de aperto de caixa ou oportunidade de poupança.

O **BudgetInteligente** centraliza lançamentos, contas bancárias e reservas em um painel único, automatiza a atualização de status e saldos e gera alertas/recomendações automáticas com base no impacto financeiro de cada movimentação.

## Principais Funcionalidades
* **Gestão de Lançamentos (`NovoLancamento`):** cadastro e manipulação de receitas e despesas vinculadas a categorias, tipos, status e contas.
* **Dashboard Financeiro (`DashboardFinanceiro`):** visualização consolidada de saldos por conta (`CaixaBanco`), gráfico financeiro, tabela de lançamentos e ação de **"Dar Baixa"** com atualização de status e saldo.
* **Transferência e Reserva (`SimularTransferenciaReserva`):** movimentação e simulação de valores entre contas/reservas com validação de saldo e contas distintas.
* **Automação Inteligente (`AvaliarSaudeFinanceira`):** avalia o saldo projetado e o valor do lançamento para emitir alertas de saldo baixo ou sugestões de reserva, exibidos no dashboard e ocultados automaticamente após 5 segundos.

## Arquitetura da Aplicação
O projeto segue os princípios da **Arquitetura Canvas**, separando responsabilidades em camadas:
* **Interface:** telas (`DashboardFinanceiro`, `NovoLancamento`), interações, exibição de indicadores/gráficos e feedback visual.
* **Core:** regras de negócio e workflows, incluindo `AvaliarSaudeFinanceira` e `SimularTransferenciaReserva`.
* **Foundation:** modelagem de dados e entidades (`Lancamento`, `Categoria`, `StatusLancamento`, `TipoLancamento`, `CaixaBanco`) e componentes reutilizáveis/base.

## Tecnologias e Recursos Utilizados
* **OutSystems Reactive Web**
* **OutSystems UI** e **OutSystems Charts**
* **Componentes do OutSystems Forge** (ex.: `InputMaskReact` para formatação de valores)
* **JavaScript** (temporizador de 5 segundos no `OnReady` para ocultar o banner de automação)

## Recurso de Automação / Inteligência
A Server Action **`AvaliarSaudeFinanceira`** recebe a conta, o valor e se o lançamento é despesa, calcula o saldo projetado e aplica regras automáticas:
* **Alerta de saldo baixo:** quando uma despesa projeta saldo abaixo do limite definido, gera um alerta recomendando cautela nos gastos.
* **Sugestão de reserva/meta:** quando há uma entrada relevante, sugere avaliar o direcionamento de parte do valor para reserva/transferência.

A mensagem é repassada ao `DashboardFinanceiro`, exibida no banner `.alert-automacao` e removida automaticamente após 5 segundos.

## Prints da Aplicação
> Substitua os caminhos abaixo pelas suas capturas de tela (ex.: pasta `prints/` no repositório):
* `![Dashboard Financeiro](DASHBOARD.png)` — Visão geral de contas, gráfico, tabela e ação "Dar Baixa".
* `![Novo Lançamento](prints/LANCAMENTO_DESPESA.png)` — Cadastro de lançamentos com máscara de valor e seleção de conta/categoria/tipo.
* `![Automação Inteligente](ALERT_AUTOMACAO.png)` — Banner de recomendação/alerta exibido no dashboard.
* `![Transferência / Reserva](TRANFERENCIA_SALDO_CONTA.png)` — Modal/fluxo de transferência entre contas e reservas.

## Como Testar a Solução
1. Acesse o link publicado da aplicação OutSystems: 
`[https://personal-2nmmcbim.outsystemscloud.com/BudgetInteligente/]`.
2. Cadastre ou confira as contas em `CaixaBanco` e crie um lançamento em **Novo Lançamento** (teste uma despesa que reduza o saldo abaixo do limite para ver o alerta automático ou uma receita alta para ver a sugestão de reserva).
3. No `DashboardFinanceiro`, confirme a exibição da mensagem automática (que desaparece sozinha após 5 segundos) e verifique os saldos e gráficos.
4. Clique em **"Dar Baixa"** em um lançamento pendente para validar a atualização do status e do saldo.
5. Utilize **"Transferir / Reserva"** para testar a movimentação entre contas e verificar o bloqueio em casos inválidos (como mesma conta ou saldo insuficiente).
