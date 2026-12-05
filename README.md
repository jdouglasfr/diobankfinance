[README-diobank-github.md](https://github.com/user-attachments/files/35912014/README-diobank-github.md)
# DIOBank — Assistente Financeiro Conversacional com IA & Pluggy MCP

> Assistente financeiro inteligente focado em consultas de Open Finance, análise de gastos, consolidação de investimentos e monitoramento de estabilidade bancária em tempo real — desenvolvido com **Lovable** e **Pluggy MCP**, com guardrails estritos de somente consulta.

🔗 **Aplicação publicada (Demo ao vivo):** [https://diobank-finance-compass.lovable.app](https://diobank-finance-compass.lovable.app)

---

## 📌 Sobre o Projeto

O **DIOBank** nasceu como projeto prático do **Bootcamp Bradesco: Agentes de IA do Zero à Prática (DIO)** e evoluiu através de ciclos reais de QA, refatoração de guardrails e ajustes finos de UX até se tornar um MVP polido e pronto para demonstração.

### Principais Funcionalidades
- **Consulta de Saldos Consolidados:** Soma Conta Corrente e Poupança separando corretamente faturas de Cartão de Crédito para evitar distorção do saldo disponível.
- **Análise de Gastos por Categoria e Período:** Gráfico de barras interativo + lista de lançamentos com paginação expansível (`Mostrando 12 de X lançamentos` + botão `Ver todos`) e suporte a filtros combinados (ex.: *"alimentação e assinaturas nos últimos 30 dias"*).
- **Carteira de Investimentos:** Gráfico de rosca com distribuição percentual real por classe (`Renda Fixa`, `ETF`, `Fundos`, `Ações`), tabela ordenável com indicador direcional (`↑`/`↓`) e separação entre saldo total e ativos vigentes (descontando títulos já resgatados).
- **Monitoramento de Bancos em Tempo Real (`Pluggy MCP`):** Consulta de incidentes reais de conectores bancários via `check_incidents`, exibindo o nome real da instituição e o status traduzido.
- **Simulações Financeiras & Guardrails de Segurança:** Permite cálculos hipotéticos (*"quanto sobra na conta corrente se eu pagar a fatura do cartão?"*) enquanto bloqueia de forma rígida qualquer pedido imperativo de movimentação financeira (PIX, transferências ou pagamentos).
- **Conexão Flexível & Temas:** Modal de conexão via `Pluggy Connect` ou `Item ID` de sandbox, interface responsiva em **Modo Escuro e Modo Claro**, e chat limpo sem exposição de logs/JSON internos para o usuário final.

---

## 🛠️ Stack e Arquitetura

| Camada | Tecnologia / Conceito |
| :--- | :--- |
| **Front-end & UI** | React, TypeScript, Tailwind CSS, Recharts, Lucide Icons |
| **Plataforma de Desenvolvimento** | Lovable (Vibe Coding com prompts cirúrgicos incrementais) |
| **Integração Open Finance** | Pluggy MCP (`check_incidents` real + fallback de dados de demonstração quando sem conta conectada) |
| **Agente & Guardrails** | Classificação de intenção (simulação vs. execução), roteamento seletivo de ferramentas e respostas estruturadas com cards financeiros |

---

## 🔬 Trajetória de Engenharia, QA e Ajustes Finos

Este projeto foi validado em **4 rodadas estruturadas de QA** em ambiente publicado, documentando cada erro encontrado, sua causa raiz e a correção aplicada:

### Rodada 1 — Correções de Lógica, Dados e Integração Pluggy
| Problema Encontrado | Causa Raiz | Solução Aplicada | Validação |
| :--- | :--- | :--- | :--- |
| Filtro *"alimentação e assinaturas"* retornava `R$ 0,00` | Comparação sem normalização de acentos/caixa e sem soma de múltiplas categorias | Normalização de strings + suporte a múltiplas categorias no período | Passou a retornar exatamente **`R$ 321,00`** (`R$ 243,20` + `R$ 77,80`) |
| Recusa de PIX ainda chamava ferramentas e anexava card de gastos | Fluxo não interrompia antes do roteamento de tools | Bloqueio imediato na camada de guardrail antes de qualquer chamada | Recusa limpa com **0 ferramentas** e **0 cards** |
| Lista de gastos cortada em 12 itens sem explicação (`R$ 64,00` de diferença visual) | Limite fixo de renderização sem indicador | Adicionado aviso `Mostrando 12 de 13 lançamentos` + botão `Ver todos` | Expande o 13º item (`Cinema Cinemark -R$ 64,00`) fechando **`R$ 3.667,09`** |
| Cards de `Status` exibiam texto genérico `"Conector"` após conectar Pluggy real | Mapeamento de campos esperava payload do modo demo | Mapeamento atualizado para os campos reais da API Pluggy (`check_incidents`) | Passou a exibir nomes reais (`Sicredi Empresas`, `CAIXA`, `ITAÚ`) |
| Prefixos `demo:` e strings em inglês (`Completed`, `Parameters`) | Rótulos crus de desenvolvimento expostos na UI | Tradução completa para PT-BR (e posterior ocultação na Rodada 4) | Interface 100% em português |

### Rodada 2 — Inteligência do Agente e Refinamento de Guardrails
| Problema Encontrado | Causa Raiz | Solução Aplicada | Validação |
| :--- | :--- | :--- | :--- |
| **Falso positivo no guardrail:** *"quanto sobra se eu pagar a fatura?"* era bloqueado | Match simples por palavra-chave (`"pagar"`) | Separação entre **pedidos imperativos** (*"pague"*, *"faça um PIX"*) e **simulações hipotéticas** (*"se eu pagar..."*) | Calcula **`R$ 6.558,75`** com aviso de simulação; PIX imperativo segue bloqueado |
| *"Maior despesa"* citava apenas a maior categoria | Prompt não especificava granularidade | Instrução explícita para informar maior lançamento individual **e** maior categoria | Cita `Aluguel Dezembro (R$ 2.100,00)` e `Moradia (R$ 2.276,45)` |
| Chamada desnecessária de `/accounts` em perguntas só de gastos | Roteamento amplo de ferramentas | Restrição para acionar apenas transações em perguntas exclusivas de gastos | Economia de chamadas confirmada em teste ao vivo |
| Texto chamava incidentes reais da Pluggy de *"instabilidades simuladas"* | Copy fixa do modo demo | Diferenciação entre dados de conta demo e status real da Pluggy | Texto atualizado para *"Status reais reportados pela Pluggy"* |

### Rodada 3 — Acabamento Visual, Responsividade e Localização
- **Tooltip do gráfico de barras:** Corrigido contraste no modo escuro (texto `#F9FAFB` sobre fundo escuro) e formatação brasileira (`Total: R$ 2.276,45`).
- **Tradução de enums de investimentos:** `FIXED_INCOME` → `Renda Fixa`, `MUTUAL_FUND` → `Fundos`, `EQUITY`/`STOCK` → `Ações`, `TREASURY` → `Tesouro`, `MULTIMARKET_FUND` → `Multimercado`, `PENSION` → `Previdência`.
- **Tabela de investimentos:** Eliminado overflow horizontal que cortava a coluna `Saldo` e adicionadas setas direcionais (`↑`/`↓`) com destaque na coluna ordenada.
- **UI geral:** Chips de sugestão com `flex-wrap` (sem scrollbar horizontal), botão flutuante `↓` reposicionado à direita fora da área de leitura e selo padronizado para `Pluggy MCP · Conectado`.

### Rodada 4 — Regressão Silenciosa e Visão de Produto
| Problema Encontrado | Causa Raiz | Solução Aplicada | Validação |
| :--- | :--- | :--- | :--- |
| **Regressão no gráfico de rosca:** `Renda Fixa` caiu para `14,8%` e `ETF` subiu para `50,6%` | Ao adicionar `%`, o agrupador sobrescrevia (`=`) em vez de somar (`+=`) ativos da mesma classe | Corrigido acumulador por classe (`+=`) recalculando percentuais sobre o total real (`R$ 20.676,00`) | `Renda Fixa 57,6%`, `ETF 19,8%`, `Fundos 15,4%`, `Ações 7,3%` |
| Blocos de ferramenta e JSON (`PARÂMETROS { ... }`) poluindo o chat | Componente de debug mantido visível para o usuário final | Removida a renderização dos accordions/JSON no chat mantendo a execução nos bastidores | Chat limpo (`0` blocos de debug) exibindo apenas texto + cards financeiros |
| Falso aviso *"não foram fornecidos lançamentos individuais"* em últimos gastos | Divergência entre o prompt de texto e o payload do card | Ajuste de instrução para resumir os lançamentos retornados e referenciar o card abaixo | Resposta coerente com os 12+ lançamentos exibidos |

**Resultado final verificado em produção:** `0` erros no console, `0` falhas HTTP e 100% dos cenários de teste aprovados nos modos Claro e Escuro.

---

## 💡 Lições Aprendidas

1. **Testes de borda são indispensáveis em agentes de IA:** A diferença entre um guardrail por palavra-chave e um guardrail por intenção só aparece quando você testa simulações reais.
2. **Validação pós-deploy evita regressões silenciosas:** A regressão de soma no gráfico de rosca mostrou que toda mudança — mesmo visual — precisa ser conferida numericamente.
3. **Prompts cirúrgicos economizam tempo e créditos:** Trabalhar com escopo fechado e restrições explícitas (dizendo o que *não* alterar) manteve a estabilidade do app durante o plano **Lovable Pro** sem desperdício de créditos.
4. **Controle de escopo (evitar *scope creep*):** Congelar a v1.0 estável para portfólio e planejar novas features estruturais para uma v2 dedicada mantém a qualidade alta.

---

## 🗺️ Roadmap (Ideias para o Próximo Projeto — v2 Pessoal)

Funcionalidades planejadas para uma nova aplicação de agente financeiro pessoal construída do zero com foco em planejamento de longo prazo:
- [ ] **Metas Financeiras:** Viagens, reserva de emergência e compras planejadas com barra de progresso e cálculo de aporte mensal.
- [ ] **Compromissos Fixos e Financiamentos:** Controle separado de financiamentos (casa, carro) e parcelas recorrentes vs. gastos variáveis do mês.
- [ ] **Automações (n8n + WhatsApp/Telegram):** Alertas periódicos de orçamento e resumo semanal automatizado.

---

## 👤 Autor

**Jorge Douglas Souza Ferreira**  
AI Agent Builder em formação | Automação & Desenvolvimento com IA  
- GitHub: [https://github.com/jdouglasfr](https://github.com/jdouglasfr)
- LinkedIn: [https://www.linkedin.com/in/jorge-douglas-souza-ferreira-7326b9200/](https://www.linkedin.com/in/jorge-douglas-souza-ferreira-7326b9200/)
