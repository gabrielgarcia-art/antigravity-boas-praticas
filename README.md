# Boas Práticas no Google Antigravity — Economia de Tokens, Agilidade e Qualidade

Repositório compartilhável com o **Manual de Boas Práticas** (em PDF e Markdown) e o **arquivo de regras globais** pronto para ser adotado por qualquer usuário ou equipe que utilize o **Google Antigravity**.

---

## Conteúdo do Repositório

| Arquivo | Para que serve |
| :--- | :--- |
| [`MANUAL_BOAS_PRATICAS_ANTIGRAVITY.pdf`](./MANUAL_BOAS_PRATICAS_ANTIGRAVITY.pdf) | Versão executiva em **PDF** pronta para leitura, download e compartilhamento com o time. |
| [`MANUAL_BOAS_PRATICAS_ANTIGRAVITY.md`](./MANUAL_BOAS_PRATICAS_ANTIGRAVITY.md) | Versão em **Markdown** do manual completo (modelos, custos, gestão de contexto, prompts e arquitetura). |
| [`boas-praticas-antigravity-regra.md`](./boas-praticas-antigravity-regra.md) | Arquivo de **regra automática (`always_on`)** para instalar no Antigravity. |
| [`.agents/rules/boas-praticas-antigravity.md`](./.agents/rules/boas-praticas-antigravity.md) | Mesma regra já configurada para ativação automática ao clonar este repositório. |

---

## Instalação Rápida da Regra (1 Comando)

Instale a regra globalmente para que o Antigravity aplique as boas práticas em **todos os seus projetos e conversas**:

### Windows (PowerShell)
```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\rules" | Out-Null
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/gabrielgarcia-art/antigravity-boas-praticas/main/boas-praticas-antigravity-regra.md" -OutFile "$env:USERPROFILE\.gemini\config\rules\boas-praticas-antigravity.md"
```

### macOS / Linux
```bash
mkdir -p ~/.gemini/config/rules
curl -fsSL "https://raw.githubusercontent.com/gabrielgarcia-art/antigravity-boas-praticas/main/boas-praticas-antigravity-regra.md" -o ~/.gemini/config/rules/boas-praticas-antigravity.md
```

### Por Projeto (Compartilhado com a Equipe via Git)
Copie [`boas-praticas-antigravity-regra.md`](./boas-praticas-antigravity-regra.md) para dentro do seu repositório em:
```text
.agents/rules/boas-praticas-antigravity.md
```

---

## Principais Hábitos que Economizam de 70% a 85% dos Tokens

1. **1 Entrega = 1 Chat (e uso de `/compact`):** evita carregar históricos antigos de 200K–500K tokens quando o cache expira entre sessões.
2. **Modelo certo para cada demanda:** use **`Orchestrator`** para o dia a dia, **`Hydrogen`** para rotinas simples e reserve `Argon`/`Carbon` para engenharia crítica.
3. **Separação Layout × Dados e Modularização:** mantenha dados (`.json`/`.js`) separados do HTML de dashboards e divida scripts extensos em módulos menores.
4. **Menos imagens, mais dados estruturados:** prefira `.xlsx`, `.csv`, links do Drive/Sheets ou queries SQL antes de enviar prints no chat.
5. **Delegação com `/browser` e subagentes (`research`):** mantenha navegações web e varreduras amplas fora da janela principal da conversa.
