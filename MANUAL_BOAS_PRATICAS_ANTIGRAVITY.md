# Manual de Boas Práticas no Antigravity — Economia de Tokens, Agilidade e Qualidade

Este manual reúne, de forma prática e aplicável por qualquer usuário, as estratégias recomendadas para **reduzir em até 70%–85% o consumo de tokens e custos no Antigravity** mantendo (ou até aumentando) a velocidade e a qualidade das entregas.

> **Kit de Implementação Rápida:** Este manual acompanha o arquivo de regra pronta para uso [`boas-praticas-antigravity-regra.md`](./boas-praticas-antigravity-regra.md), que automatiza grande parte dessas práticas diretamente no comportamento do agente.

---

## 1. Entendendo Como os Tokens São Consumidos (e Cobrados)

Cada vez que você envia uma mensagem ou o agente executa uma ferramenta (ler um arquivo, rodar um comando, clicar em uma página), **todo o histórico acumulado daquela conversa** é reenviado ao modelo:

1. **Input Novo (Sem Cache) — O mais caro:** Tudo o que entra pela primeira vez no contexto **e todo o histórico antigo quando o cache expira** (após pausas entre sessões ou de um dia para o outro).
2. **Cache Read (Leitura de Cache) — 90% a 95% de desconto:** Enquanto você interage continuamente dentro da janela ativa (~5 minutos), o histórico já lido aproveita o cache implícito por uma fração do preço.
3. **Output + Thinking Tokens — O maior custo unitário por token:** Inclui tanto o texto final quanto o raciocínio interno do modelo (`Low`, `Medium`, `High`, `Extra`).

**Principal vilão de custo:** Reaproveitar o mesmo chat por dias ou semanas ("mega-chats" de 200K a 500K tokens). Quando o cache expira de um dia para o outro, um pedido simples como *"atualize o repositório"* ou *"mude a vírgula"* acaba pagando pelo reprocessamento inteiro de centenas de milhares de tokens antigos.

---

## 2. Gestão Inteligente de Conversas

### A. Regra de Ouro: "1 Entrega = 1 Chat"
* **Abra um novo chat** para cada tarefa independente, rotina diária ou cliente diferente.
* **Nunca** use um chat antigo de desenvolvimento pesado apenas para rodar comandos rápidos do dia a dia (`git pull`, checagem de alertas, consulta rápida no banco).

### B. Use `/compact` ao Mudar de Etapa no Mesmo Projeto
* Se você concluiu uma etapa longa (ex.: investigou e fechou a query SQL) e agora vai iniciar outra (ex.: gerar a apresentação ou ajustar o dashboard), digite **`/compact`** antes do próximo pedido.
* Isso resume o essencial e descarta logs, tentativas e saídas gigantes de terminal da janela de contexto.

### C. Trabalhe em "Blocos Quentes" e Agrupe Ajustes (Batching)
* **Agrupe revisões:** Em vez de mandar 5 mensagens curtas separadas (*"mude a cor"*, *"troque ponto por vírgula"*, *"remova o travessão"*), liste os 4 ou 5 ajustes juntos em uma única mensagem.
* **Aproveite o cache ativo:** Faça suas rodadas de revisão em sequência enquanto o cache está quente, em vez de espaçar pequenos ajustes ao longo de várias horas no mesmo chat.

---

## 3. Escolha Certa de Modelo e Nível de Raciocínio

| Modelo | Preço Base por 1M Tokens *(Input / Cache / Output)* | Quando Usar |
| :--- | :---: | :--- |
| **`Orchestrator`** *(Recomendado)* | **Híbrido** *(Carbon/Neon planeja + Hydrogen executa)* | **Padrão para 80% do dia a dia:** criação de relatórios `.pptx`, dashboards, novos scripts ETL, features e refatorações. Une planejamento sênior com execução ~62% mais barata. |
| **Gemini 4 Hydrogen** *(ou 3.8 Flash)* | **US$ 1,50 / US$ 0,075 / US$ 7,50** | **Rotinas diárias e tarefas mecânicas:** `git pull`, checagem de falhas de ETL, consultas simples no banco, formatações, rondas automáticas e scripts já prontos. |
| **Gemini 4 Neon** | **US$ 3,00 / US$ 0,15 / US$ 15,00** | **Análises estratégicas e redação densa:** cruzamento de pesquisas qualitativas com dados quantitativos, *Disaster Checks*, planos de mídia e documentos executivos. |
| **Gemini 4 Argon / Carbon** | **US$ 4,00 / US$ 0,20 / US$ 20,00** | **Apenas para engenharia crítica:** depuração complexa onde cada passo exige raciocínio máximo, arquitetura do zero ou problemas difíceis de DOM/infraestrutura. |
| **Claude Sonnet 5.5** *(Parceiro)* | **US$ 2,00 / US$ 0,10 / US$ 10,00** | Excelente alternativa para interfaces React/Tailwind, componentes visuais e refino de texto com metade do custo do Opus/Argon. |
| **Claude Opus 5.5** *(Parceiro)* | **US$ 4,00 / US$ 0,20 / US$ 20,00** | Revisões arquiteturais profundas e textos críticos de alta sensibilidade. |

### Ajuste o Nível de Pensamento (`Low`, `Medium`, `High`, `Extra`)
* **`Low`:** Comandos mecânicos, rodar scripts existentes, extrair tabelas simples.
* **`Medium` (Ideal):** Resolve com folga 90% das análises, códigos e apresentações.
* **`High`:** Apenas para investigações complexas de causa-raiz (discrepâncias de dados, bugs difíceis).

---

## 4. Boas Práticas de Prompts e Contexto Inicial

### A. Prompt "Zero Ambiguidade" com `@arquivo`
Reduza rodadas de tentativa e erro especificando na 1ª mensagem:
1. **Arquivo base (`@`)** ou tabela exata.
2. **Escopo e período** do que deve ser entregue.
3. **Restrições obrigatórias** (o que *não* incluir, formato esperado).

> *Exemplo bom:* `"Usando @SEBRAE/gerar_relatorio_20out_30nov.py como base, gere o deck de 01/12 a 15/12 cruzando TBL_Redes_Sociais_Geral + TBL_Google_Pmax. Não inclua comparativo com outras campanhas e mantenha o espaço em branco se faltar imagem."`

### B. Alinhe Antes com `/plan` ou `/grill-me`
Para entregas grandes ou inéditas, use **`/plan`** ou **`/grill-me`** para validar a estrutura antes da execução. Alinhar um plano curto evita refazer centenas de linhas de código ou slides inteiros.

### C. Abra o Workspace (Projeto) Certo
Sempre adicione/abra a pasta do projeto em **Projects** no menu lateral esquerdo antes de pedir tarefas. Isso evita que o agente gaste dezenas de chamadas listando pastas para descobrir onde estão os arquivos.

---

## 5. Imagens, Web (`/browser`) e Pesquisas Amplas (`research`)

### A. Cuidado com Imagens e Prints
* Cada imagem enviada no chat consome milhares de tokens visuais **em todos os turnos seguintes** daquela conversa.
* **Sempre priorize formatos leves:** planilhas (`.xlsx`, `.csv`), links do Google Drive/Sheets, texto copiado ou consulta direta ao banco de dados.
* Se precisar enviar um print para corrigir um bug visual, execute **`/compact`** logo após a correção.

### B. Delegue Tarefas Web para `/browser`
* Para cliques em série, preenchimento de formulários ou inspeção de UI (ex.: Looker Studio, GTM, landing pages), use **`/browser`** (subagente de navegador).
* Ele roda isolado (em modelo rápido/econômico) e devolve apenas o resumo final, evitando poluir sua conversa principal com árvores DOM enormes.

### C. Use Subagentes (`research`) para Investigações Amplas
* Para varreduras de múltiplos arquivos ou pesquisas extensas em diversas fontes (ex.: *Disaster Check* de influenciadores, auditorias multi-repositório, rondas de notícias), peça o uso de subagentes de pesquisa para isolar o volume bruto de leitura.

---

## 6. Arquitetura Econômica de Projetos (Scripts, Dashboards e Skills)

1. **Separe Layout e Dados em Dashboards:**
   Nunca misture milhares de linhas de dados dentro do arquivo HTML/React de layout. Mantenha a interface (`dashboard.html`) separada dos dados (`dados_*.json` / `.js`) para que atualizações futuras mexam apenas no JSON.
2. **Modularize Scripts Grandes:**
   Scripts extensos (>400 linhas) devem ser divididos em módulos pequenos por responsabilidade (configuração, extratores, helpers visuais e pipeline principal), preservando um arquivo entrypoint curto para execução.
3. **Transforme Rotinas em Scripts Determinísticos + Índice Central:**
   Em vez de pedir em linguagem natural toda semana *"verifique o que falhou hoje"*, crie um script consolidado de diagnóstico e catalogue todos os scripts executáveis em um índice (`INDICE_SCRIPTS.md` ou via painel lateral em um **MCP App** com ferramentas `visibility: ["app"]` para gastar **0 tokens** no chat).
4. **Persista Aprendizados em Skills (`/learn`) e `GEMINI.md`:**
   Sempre que descobrir uma regra de negócio, caminho de executável Python, schema de tabela ou padrão de slide de um cliente, salve em uma Skill (`~/.gemini/config/skills/<nome>/SKILL.md`) para que o agente nunca precise redescobrir isso do zero.
5. **Desative Plugins e MCPs Ociosos:**
   Mantenha ativos apenas os plugins que utiliza na sua rotina; cada plugin habilitado injeta definições de ferramentas no início de toda conversa.

---

## 7. Como Implementar o Arquivo de Regras para Qualquer Usuário

O arquivo [`boas-praticas-antigravity-regra.md`](./boas-praticas-antigravity-regra.md) já vem pronto com o cabeçalho YAML (`trigger: always_on`) exigido pelo Antigravity.

### Opção 1 — Instalar Globalmente (Vale para todos os seus chats e projetos)
Copie o arquivo para a pasta global de regras do seu usuário:
* **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\rules" | Out-Null
  Copy-Item ".\boas-praticas-antigravity-regra.md" "$env:USERPROFILE\.gemini\config\rules\boas-praticas-antigravity.md"
  ```
* **macOS / Linux:**
  ```bash
  mkdir -p ~/.gemini/config/rules
  cp ./boas-praticas-antigravity-regra.md ~/.gemini/config/rules/boas-praticas-antigravity.md
  ```

### Opção 2 — Instalar em um Repositório / Equipe (Compartilhado via Git)
Copie o arquivo para dentro da pasta do projeto:
```text
<raiz-do-projeto>/.agents/rules/boas-praticas-antigravity.md
```
Qualquer pessoa do time que clonar o repositório passará a seguir as regras automaticamente.

---

## 8. Checklist Rápido de Uso Diário

- [ ] Estou abrindo um **chat novo** (ou rodei `/compact`) para esta tarefa?
- [ ] Estou usando **`Orchestrator`** (ou **`Hydrogen`** para rotinas simples) em vez de travar o modelo mais caro em `High`?
- [ ] Passei o arquivo base com `@` e as restrições logo no primeiro prompt?
- [ ] Troquei prints/imagens por `.xlsx`, `.csv`, link do Drive ou consulta ao banco sempre que possível?
- [ ] Tarefas web e pesquisas amplas estão sendo delegadas para `/browser` ou subagentes?
