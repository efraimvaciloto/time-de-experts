# experts — Time de Conselheiros (Marketing & Vendas)

Plugin Claude Code com **9 conselheiros estratégicos** em formato de slash command. Cada um destila o sistema mental de um expert real e aplica frameworks acionáveis ao seu negócio.

## Os 9 experts

| Comando | Expert | Especialidade |
|---------|--------|---------------|
| `/conselheiro-priestley` | **Daniel Priestley** | Negócio, escala, atenção, posicionamento, KPI 5P's, Oversubscribed |
| `/conselheiro-hormozi` | **Alex Hormozi** | Oferta, preço, garantia, LTV, Grand Slam Offer, Value Equation |
| `/conselheiro-cardone` | **Grant Cardone** | Execução comercial 10X, follow-up, fechamento, objeção |
| `/conselheiro-godin` | **Seth Godin** | Posicionamento, Smallest Viable Market, Story, Purple Cow |
| `/conselheiro-gary-vee` | **Gary Vaynerchuk** | Volume de conteúdo, atomização, personal brand, platform-native |
| `/conselheiro-belfort` | **Jordan Belfort** | Way of the Wolf — Three Tens, Looping, Tonality, High-Ticket Close |
| `/conselheiro-brunson` | **Russell Brunson** | Value Ladder, Perfect Webinar, Funnel Framework, Soap Opera |
| `/conselheiro-kennedy` | **Dan Kennedy** | Magnetic Marketing, Sales Letter, Premium Positioning |
| `/conselheiro-robbins` | **Tony Robbins** | State management (Triad), Six Human Needs, Raving Fan |

## Instalação

### Opção A — Plugin via marketplace (recomendado)

No Claude Code:

```
/plugin marketplace add /caminho/para/experts
/plugin install experts@experts
```

Ou se você fez fork no GitHub:

```
/plugin marketplace add seu-usuario/experts
/plugin install experts@experts
```

### Opção B — Instalação manual (sem plugin)

Copie os comandos para o diretório de comandos global do Claude Code:

```bash
mkdir -p ~/.claude/commands
cp commands/*.md ~/.claude/commands/
# E mantenha cerebro-consulta/ acessível ao Claude (ex.: link simbólico ou caminho absoluto no command)
```

## Adapte ao seu negócio (1 minuto)

Os comandos esperam um arquivo `contexto-empresa/CONTEXTO.md` na raiz do seu projeto, contendo o resumo do seu negócio (ICP, oferta, preço, métricas, travamento). Veja [`SETUP.md`](./SETUP.md) para o template.

Sem esse arquivo, o conselheiro vai pedir os dados-chave inline antes de responder.

## Como funciona

Cada slash command:

1. **Carrega a persona** do expert em `cerebro-consulta/<expert>/persona.md` (mantras, frameworks, lentes mentais)
2. **Lê o seu contexto** de `contexto-empresa/CONTEXTO.md` (se existir) ou pede inline
3. **Diagnostica** sua situação aplicando as lentes mentais do expert
4. **Aponta a alavanca prioritária** com base nos frameworks dele
5. **Devolve ação concreta** — script, sequência, plano, fix — pronta pra executar

Cada conselheiro tem **modos** (consulta, diagnóstico, plano, crítica, etc.) — veja [`CLAUDE.md`](./CLAUDE.md) para a tabela completa de "quando usar cada um e em qual modo".

## Exemplo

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

## Estrutura do plugin

```
experts/
├── .claude-plugin/
│   ├── plugin.json          ← metadata do plugin
│   └── marketplace.json     ← metadata pra /plugin marketplace add
├── commands/                ← 9 slash commands /conselheiro-*
├── cerebro-consulta/        ← persona destilada de cada expert
├── CLAUDE.md                ← guia de uso (quando invocar cada um)
├── SETUP.md                 ← template de contexto-empresa/
├── README.md                ← este arquivo
└── LICENSE
```

## Licença

Uso restrito conforme [`LICENSE`](./LICENSE). Distribuição não autorizada é proibida.
