# Time de Experts (Marketing & Vendas)

9 conselheiros estratégicos em formato de **Claude Code Skills** — cada um destila o sistema mental de um expert real e aplica frameworks acionáveis ao seu negócio.

## Os 9 experts

| Skill | Expert | Especialidade |
|-------|--------|---------------|
| `/conselheiro-priestley` | **Daniel Priestley** | Negócio, escala, atenção, posicionamento, KPI 5P's, Oversubscribed |
| `/conselheiro-hormozi` | **Alex Hormozi** | Oferta, preço, garantia, LTV, Grand Slam Offer, Value Equation |
| `/conselheiro-cardone` | **Grant Cardone** | Execução comercial 10X, follow-up, fechamento, objeção |
| `/conselheiro-godin` | **Seth Godin** | Posicionamento, Smallest Viable Market, Story, Purple Cow |
| `/conselheiro-gary-vee` | **Gary Vaynerchuk** | Volume de conteúdo, atomização, personal brand, platform-native |
| `/conselheiro-belfort` | **Jordan Belfort** | Way of the Wolf — Three Tens, Looping, Tonality, High-Ticket Close |
| `/conselheiro-brunson` | **Russell Brunson** | Value Ladder, Perfect Webinar, Funnel Framework, Soap Opera |
| `/conselheiro-kennedy` | **Dan Kennedy** | Magnetic Marketing, Sales Letter, Premium Positioning |
| `/conselheiro-robbins` | **Tony Robbins** | State management (Triad), Six Human Needs, Raving Fan |

## Como funciona

Cada skill é um arquivo Markdown que o Claude Code carrega quando você invoca `/conselheiro-<nome>`. O skill orienta o agente a:

1. **Diagnosticar** sua situação aplicando as lentes mentais do expert
2. **Apontar a alavanca prioritária** com base nos frameworks dele
3. **Devolver ação concreta** — script, sequência, plano, fix — pronta para executar

Cada conselheiro tem **modos** (consulta, diagnóstico, plano, crítica, etc.) — veja [`CLAUDE.md`](./CLAUDE.md) para a tabela completa de "quando usar cada um".

## Início rápido

1. Coloque a pasta `experts/` num diretório acessível ao Claude Code (ex.: junto ao seu projeto, ou em `~/.claude/skills/`).
2. Leia [`SETUP.md`](./SETUP.md) para adaptar ao seu negócio (5 minutos).
3. Invoque `/conselheiro-<nome>` no Claude Code.

Exemplo:
```
/conselheiro-hormozi modo: auditoria-oferta. Vendo curso de fotografia por R$ 1.997.
Conversão de check-out tá em 1.8%. O que tá errado?
```

## Combinando experts

Os 9 são **complementares**. Padrões úteis:

- **Lançamento novo:** Godin (posicionamento) → Hormozi (oferta) → Brunson (funil) → Cardone (execução)
- **Conversão baixa em call:** Belfort (tonality + loops) + Hormozi (oferta) + Robbins (state do vendedor)
- **Crescimento de marca:** Gary Vee (volume) + Brunson (attractive character) + Kennedy (sales letters)
- **Travamento estratégico:** Priestley (diagnóstico) → escolher expert da alavanca prioritária

## Material-fonte

- **Daniel Priestley:** 22 vídeos transcritos em `cerebro-consulta/daniel-priestley/transcricoes/` (~86k palavras)
- **Demais experts:** persona destilada (mantras, frameworks, lentes mentais) em `cerebro-consulta/<expert>/persona.md`

## Licença

Uso restrito conforme [`LICENSE`](./LICENSE). Distribuição não autorizada é proibida.
