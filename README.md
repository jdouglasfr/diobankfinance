[README-diobank.md](https://github.com/user-attachments/files/35847762/README-diobank.md)
# DIOBank — Assistente Financeiro Conversacional com Pluggy MCP

Aplicação web de **assistente financeiro conversacional** desenvolvida como **Projeto Final** do **Bootcamp Bradesco – Agentes de IA do Zero à Prática (DIO)**, utilizando o **Lovable** e arquitetura inspirada no **Pluggy MCP** (*Model Context Protocol*) para consulta segura de dados financeiros.

🔗 **Acesse a aplicação publicada:** [https://diobank-finance-compass.lovable.app/](https://diobank-finance-compass.lovable.app/)

---

## 1. Sobre o Projeto

O **DIOBank** permite conversar em linguagem natural (em Português do Brasil) com dados financeiros consolidados, exibindo respostas acompanhadas de **widgets visuais interativos** e **rastreamento transparente das consultas** realizadas pelo agente.

### Princípio de Segurança (Somente Leitura)
O assistente opera exclusivamente em **modo consulta**:
- Não executa transferências, pagamentos ou transações **PIX**.
- Solicitações desse tipo são bloqueadas com resposta explicativa ao usuário.

---

## 2. Funcionalidades Implementadas (MVP Atual)

- **Chat Financeiro com Histórico:** criação de múltiplas conversas (`/c/<id>`), renomeação automática pelo primeiro prompt e exclusão de conversas na barra lateral.
- **Widgets Visuais Ricos:**
  - **Resumo de Saldos (`Contas`):** consolidação de saldo em conta corrente e poupança (`R$ 11.582,17` no ambiente demo), separando faturas de cartão de crédito.
  - **Carteira de Investimentos (`Investimentos`):** total consolidado (`R$ 20.676,00`), gráfico de distribuição (*donut*) e tabela ordenável por nome, tipo/subtipo, status e saldo.
  - **Gastos por Categoria:** listagem detalhada de despesas com totalizador (`R$ 3.667,09` nos dados demo).
  - **Saúde dos Conectores (`Status`):** consulta ao status operacional dos bancos integrados (ex.: alertas de instabilidade como *Banco Inter – Degradado* e *Mercado Pago – Fora do ar*).
- **Transparência de Tool Calls:** seções expansíveis exibindo os endpoints simulados consultados pelo agente (`demo: /accounts`, `/v2/investments`, `/v2/transactions`, `check_incidents`) e seus parâmetros.
- **Modal de Conexão Bancária (`Conectar Banco`):** interface preparada para o fluxo **Pluggy Connect** e teste por **Item ID** em ambiente Sandbox.
- **Interface Responsiva e Temas:** layout adaptável para desktop e mobile (menu recolhível) com alternância entre modo escuro e modo claro.

---

## 3. Status Atual e Limitações Conhecidas

> **Transparência sobre o desenvolvimento:** Durante a construção deste projeto no Lovable, **os créditos da plataforma se esgotaram antes da conclusão dos ajustes finais**. Por esse motivo, o sistema está funcional em **Modo Demo (Pluggy Sandbox Simulado)**, mas apresenta algumas partes incompletas e bugs conhecidos que não puderam ser corrigidos no Lovable até o momento:

1. **Integração ao vivo com a Pluggy pendente:** o botão `Abrir Pluggy Connect` permanece desabilitado aguardando a configuração final das credenciais reais da Pluggy, e o fluxo `Testar com Item ID` opera com dados simulados (`SANDBOX_DEMO`).
2. **Filtro de período/categoria no chat:** consultas com recorte temporal (ex.: *"últimos 30 dias"* em alimentação e assinaturas) podem retornar `R$ 0,00` por divergência de data de referência dos dados simulados.
3. **Execução desnecessária de widget na recusa de PIX:** ao recusar um pedido de transferência PIX no texto, o agente ainda dispara a consulta e renderiza o widget de gastos abaixo da resposta.
4. **Alinhamento visual na tabela de investimentos (Desktop):** o gráfico lateral acaba cortando os primeiros caracteres da coluna `Nome` em determinadas larguras de tela.
5. **Acabamento de tema e tradução:** o tema claro volta para escuro ao abrir uma nova conversa, e alguns rótulos internos de API/enum ainda aparecem em inglês (`FIXED_INCOME`, `Parameters`, `Completed`).

---

## 4. Próximos Passos (Roadmap de Evolução)

- [ ] Exportar o código para o GitHub e finalizar as correções manualmente no **VS Code / Antigravity**.
- [ ] Conectar credenciais reais do **Pluggy Sandbox** via variáveis de ambiente (`.env`) para sair do modo simulado.
- [ ] Corrigir o filtro de datas nas transações, o corte da tabela de investimentos e a persistência do tema claro/escuro.
- [ ] Impedir o disparo de ferramentas financeiras quando a intenção do usuário for bloqueada pelo guardrail de leitura.

---

## Tecnologias Utilizadas
- **Lovable** (Geração e publicação da aplicação web)
- **React + TypeScript + Tailwind CSS**
- **Arquitetura de Agentes & Pluggy MCP** *(Modo Demo / Sandbox Simulado)*
