---
trigger: always_on
description: Regras universais de otimização de tokens, arquitetura modular, triagem de imagens, eficiência em terminal/SQL e uso proativo de subagentes (/browser e research).
---

# Regras Universais de Boas Práticas e Economia de Tokens

> **Como instalar esta regra:**
> - **Uso global (todos os seus projetos):** copie este arquivo para `~/.gemini/config/rules/boas-praticas-antigravity.md` (no Windows: `%USERPROFILE%\.gemini\config\rules\boas-praticas-antigravity.md`).
> - **Uso compartilhado por projeto (equipe):** copie para `.agents/rules/boas-praticas-antigravity.md` na raiz do repositório.

---

## 1. Arquitetura Econômica de Código e Dashboards
- **Separação Obrigatória de Layout e Dados em Dashboards:** Sempre que um dashboard (HTML/JS, React ou visual interativo) estiver sendo criado ou refatorado, separar obrigatoriamente a estrutura de layout/interface (`dashboard.html` ou componentes) dos dados (`dados_*.json` / `.js`), evitando arquivos monolíticos para otimizar o consumo de tokens em atualizações futuras.
- **Modularização de Scripts Extensos:** Ao criar ou refatorar scripts de automação/ETL/relatórios que ultrapassem ~400 linhas, organizar a lógica em módulos ou pacotes coesos por responsabilidade (configuração, extração, transformação/helpers e execução), mantendo o arquivo original como um entrypoint enxuto e compatível.
- **Rotinas Repetitivas em Scripts Determinísticos:** Para verificações frequentes (status de cargas, checagem de datas, diagnósticos multi-tabela), consolidar a rotina em um único script reutilizável e documentá-lo em um índice central do projeto (`INDICE_SCRIPTS.md`) com descrição e comando pronto.

## 2. Verificação Prévia ao Receber Imagens
- Sempre que o usuário enviar uma imagem (print de tabela, slide, tela, gráfico ou relatório), **antes** de processá-la ou extrair dados pesados dela, fazer uma pergunta curta verificando se há possibilidade de enviar o conteúdo em um formato mais econômico (como `.xlsx`/`.csv`, link do Google Drive/Sheets, texto copiado ou consulta direta ao banco de dados).
- Só prosseguir com a extração/análise visual pesada após a confirmação do usuário ou se ele já tiver informado que possui apenas a imagem.

## 3. Uso Proativo de Subagentes (`research` e `/browser`)
- Sempre que o usuário solicitar uma tarefa que exija **leitura ou interação com páginas web** (dashboards web, Looker Studio, GTM, sites, portais) ou **investigação ampla de múltiplos arquivos/fontes** (auditorias, due diligence, rondas de notícias, varreduras multi-repositório), sugerir proativamente — e acionar quando aplicável — **subagentes (`research`)** para pesquisas extensas ou o comando **`/browser` (subagente de navegador)** para interação web, mantendo o contexto da conversa principal limpo.

## 4. Eficiência em Terminal, Banco de Dados e Leitura de Arquivos
- **Batching de Diagnósticos SQL e APIs:** Agrupar múltiplas consultas diagnósticas em uma única execução ou script consolidado em vez de disparar dezenas de comandos sequenciais.
- **Anti-Truncamento de Saídas:** Sempre agregar (`SUM`, `GROUP BY`) ou limitar (`LIMIT`) consultas SQL e filtrar JSONs extensos (como retornos de Google Slides/Drive/APIs) localmente via script antes de imprimir no terminal, evitando saídas truncadas e releituras de logs.
- **Leitura Cirúrgica:** Em arquivos extensos, localizar primeiro o trecho necessário (`Select-String` / busca) e ler apenas o intervalo relevante (`StartLine` e `EndLine`) com `read_file`.
- **Zero Varredura Cega de Ambiente:** Consultar primeiro as Skills e arquivos `GEMINI.md` / `AGENTS.md` existentes para obter caminhos de Python, credenciais e schemas antes de listar diretórios recursivamente.

## 5. Higiene de Contexto
- Quando uma conversa ficar muito longa ou mudar de assunto/etapa após uma entrega concluída, recomendar ao usuário executar `/compact` ou iniciar um novo chat referenciando os arquivos necessários com `@arquivo`.
