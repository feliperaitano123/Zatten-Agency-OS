# Zatten Agency OS

Recursos para agencias que vendem agentes de IA no WhatsApp usando a plataforma Zatten.

---

## Zatten Agent Builder — Skill para Claude

Uma skill que transforma o Claude no seu especialista em montagem de agentes. Voce conversa, ele entrevista o cliente, e gera tudo pronto para importar na Zatten: pipeline, tags, follow-ups, prompt e o documento HTML para apresentar ao cliente.

### Como instalar

**Claude.ai (versao web — recomendado para iniciantes)**

1. Abra [claude.ai](https://claude.ai) e crie um novo Projeto
2. Em "Instrucoes do projeto", cole o conteudo do arquivo [`zatten-agent-builder/SKILL.md`](zatten-agent-builder/SKILL.md)
3. Adicione tambem o conteudo de [`zatten-agent-builder/references/schema.md`](zatten-agent-builder/references/schema.md) logo abaixo
4. Salve — pronto, o Claude ja sabe montar agentes para a Zatten

**Claude Code (CLI)**

```bash
# Clone este repositorio
git clone https://github.com/zatten-os/zatten-agency-os.git

# Copie a skill para a pasta de skills do Claude Code
mkdir -p ~/.claude/skills/zatten-agent-builder/references
cp zatten-agency-os/zatten-agent-builder/SKILL.md ~/.claude/skills/zatten-agent-builder/
cp zatten-agency-os/zatten-agent-builder/references/schema.md ~/.claude/skills/zatten-agent-builder/references/
```

Depois, em qualquer conversa no Claude Code, diga: "quero criar um novo cliente na Zatten" — ele vai ativar o fluxo automaticamente.

---

### O que a skill gera para cada cliente

```
clients/
└── nome-do-cliente/
    ├── overview.md       <- briefing interno do projeto
    ├── template.json     <- importe direto na Zatten
    └── strategy.html     <- apresente para o cliente no navegador
```

---

### Como usar depois de instalar

1. Abra o Claude e diga: **"tenho um novo cliente, quero montar o agente na Zatten"**
2. Responda as perguntas (nicho, servicos, fluxo, tom, handoff)
3. O Claude gera os 3 arquivos
4. Va na Zatten > Projetos > Novo Projeto > Importar Template > cole o `template.json`
5. Conecte o WhatsApp e o agente ja esta rodando

---

## Atualizacoes

Este repositorio e atualizado conforme a skill evolui. Para pegar a versao mais recente:

```bash
git pull
```

Ou baixe o zip atualizado pelo GitHub.

---

## Links

- Plataforma Zatten: [zatten.com.br](https://zatten.com.br)
- Suporte: fale com a equipe Zatten pelo proprio WhatsApp da plataforma
