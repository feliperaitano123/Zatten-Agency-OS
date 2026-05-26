# Zatten Template Schema Reference

The JSON template follows this structure. All fields are optional unless marked required.

## Top Level

```json
{
  "version": "1.0",           // REQUIRED
  "meta": { ... },            // REQUIRED
  "llm_attendant": { ... },   // REQUIRED
  "tags": [...],
  "columns": [...],
  "skills": [...],
  "properties": [...],
  "follow_ups": [...],
  "webhooks": [...],
  "integration_webhooks": [...],
  "mcps": [...],
  "conversions": [...],
  "unseen_message": { ... },
  "attendant_teams": [...],
  "meta_templates": [...]
}
```

## meta
```json
{
  "name": "Nome do agente",
  "description": "Descricao opcional",
  "icon": null
}
```

## llm_attendant (the AI agent config)
```json
{
  "prompt": "System prompt completo do agente",
  "functions": [ /* acoes nativas — ver abaixo */ ],
  "model": "gpt-4o",
  "llm": "OPENAI_RESPONSES",
  "temperature": 0.7,
  "top_p": 1,
  "max_tokens": 4096,
  "message_quantity": 20,         // historico de mensagens para contexto
  "message_buffer": 2,            // agrupa mensagens rapidas antes de responder
  "message_segmentation": true,   // quebra respostas longas em multiplas mensagens
  "pause_in_human_interaction": 30, // minutos que a IA fica pausada apos handoff
  "audio_interpretation": false,
  "image_interpretation": false,
  "pdf_interpretation": false,
  "reasoning": "LOW",             // NONE | MINIMAL | LOW | MEDIUM | HIGH | XHIGH
  "verbosity": "MEDIUM"           // LOW | MEDIUM | HIGH
}
```

## functions (acoes nativas da IA dentro do CRM)

### Mover lead no Kanban
```json
{
  "name": "mover_para_agendado",
  "native": true,
  "entity": "kanban",
  "action": "move",
  "target_name": "Agendado"   // nome da coluna destino
}
```

### Adicionar tag
```json
{
  "name": "tag_interessado",
  "native": true,
  "entity": "tag",
  "action": "add",
  "target_name": "interessado"
}
```

### Remover tag
```json
{
  "name": "remover_tag_em_atendimento",
  "native": true,
  "entity": "tag",
  "action": "remove",
  "target_name": "em-atendimento"
}
```

### Transferir para humano (transbordo)
```json
{
  "name": "chamar_humano",
  "native": true,
  "entity": "transbordo",
  "action": "notify"
}
```

### Desligar a IA para este lead
```json
{
  "name": "desligar_ia",
  "native": true,
  "entity": "attendant",
  "action": "shutdown"
}
```

### Agendar mensagem futura
```json
{
  "name": "agendar_followup_24h",
  "native": true,
  "entity": "schedule",
  "action": "add",
  "scheduledTime": "24h"   // ex: "30m", "2h", "1d"
}
```

### Atualizar propriedade do lead
```json
{
  "name": "salvar_procedimento",
  "native": true,
  "entity": "properties",
  "action": "update",
  "target_name": "procedimento_interesse"
}
```

### Chamar webhook externo
```json
{
  "name": "notificar_crm_externo",
  "url": "https://...",
  "native": false
}
```

## tags
```json
[
  {
    "name": "implante",
    "color": "#10B981",
    "description": "Lead interessado em implante dental"
  }
]
```

## columns (Kanban)
```json
[
  {
    "name": "Novo Lead",
    "color": "#6366F1",
    "description": "Lead acabou de entrar",
    "order": 0,
    "shutdown_ai": false,
    "transhipment": false,
    "should_trigger_automations": true
  },
  {
    "name": "Agendado",
    "color": "#10B981",
    "order": 2,
    "shutdown_ai": false
  },
  {
    "name": "Em Atendimento Humano",
    "color": "#F59E0B",
    "order": 3,
    "shutdown_ai": true,    // IA para de responder nesta coluna
    "transhipment": true    // coluna de handoff
  }
]
```

## skills (instrucoes modulares)
Blocos de instrucao que o agente carrega so quando relevante — menos tokens, menos alucinacao.

```json
[
  {
    "name": "Agendamento",
    "slug": "agendamento",
    "description": "Quando o contato quer agendar uma consulta ou avaliacao",
    "prompt": "Para agendar: pergunte o nome completo, preferencia de dia e periodo (manha/tarde). Informe que a confirmacao sera feita pela secretaria em ate 2h. Use a funcao mover_para_agendado apos confirmar interesse.",
    "associated_functions": ["mover_para_agendado", "tag_agendamento"]
  }
]
```

## properties (campos customizados do lead)
```json
[
  {
    "name": "Procedimento de Interesse",
    "slug": "procedimento_interesse",
    "description": "Qual procedimento o lead mencionou"
  }
]
```

## follow_ups
```json
[
  {
    "name": "Follow-up 24h",
    "delay": 24,
    "delay_unit": "HOURS",
    "order_follow_up": 1,
    "method": "FOLLOW_UP",
    "reengagement_message": null,
    "columns": ["Novo Lead"],   // so dispara se lead ainda nesta coluna
    "tags": null
  },
  {
    "name": "Reengajamento 3 dias",
    "delay": 3,
    "delay_unit": "DAYS",
    "order_follow_up": 2,
    "method": "RE_ENGAGEMENT",
    "reengagement_message": "Oi! Vi que voce se interessou pelos nossos servicos. Ainda posso te ajudar?",
    "columns": ["Novo Lead", "Qualificado"],
    "tags": null
  }
]
```

## mcps (integracoes via Model Context Protocol)
```json
[
  {
    "name": "Google Calendar",
    "url": "https://...",
    "headers": null,
    "status": "ACTIVE",
    "request_approval": false
  }
]
```

## unseen_message (mensagem para leads que nao abriram ainda)
```json
{
  "name": "Mensagem nao visualizada",
  "message": "Oi! Vi que minha mensagem ainda nao foi lida. Posso te ajudar com alguma duvida?"
}
```

## attendant_teams (departamentos/equipes)
```json
[
  {
    "name": "Recepcao",
    "icon": "🦷",
    "default": true
  },
  {
    "name": "Comercial",
    "icon": "💼",
    "default": false
  }
]
```

## Colors palette (use consistentemente)
```
Roxo/Indigo:  #6366F1  — novos leads, entrada
Verde:        #10B981  — convertidos, agendados
Amarelo:      #F59E0B  — em atendimento humano, pendente
Vermelho:     #EF4444  — perdidos, arquivados
Azul:         #3B82F6  — qualificados, avancando
Cinza:        #6B7280  — arquivados, frios
```
