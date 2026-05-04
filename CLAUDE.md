# CLAUDE.md — Time de Conselheiros (Experts)

Plugin Claude Code com 9 slash commands de conselheiros estratégicos, cada um aplicando o sistema mental de um expert real (Priestley, Hormozi, Cardone, Godin, Gary Vee, Belfort, Brunson, Kennedy, Robbins).

> **Origem:** extraído de `marketing/` em 2026-05-04. Os exemplos aplicados referenciam `falecomigo.ai` como case-study — adapte mentalmente para o seu contexto, ou crie `contexto-empresa/CONTEXTO.md` na raiz do seu projeto (veja [SETUP.md](./SETUP.md)).

---

## Estrutura

```
experts/
├── .claude-plugin/
│   ├── plugin.json                    ← metadata do plugin
│   └── marketplace.json               ← metadata pra /plugin marketplace add
├── CLAUDE.md                          ← este arquivo
├── README.md
├── SETUP.md
├── commands/                          ← 9 slash commands
│   ├── conselheiro-priestley.md
│   ├── conselheiro-hormozi.md
│   ├── conselheiro-cardone.md
│   ├── conselheiro-godin.md
│   ├── conselheiro-gary-vee.md
│   ├── conselheiro-belfort.md
│   ├── conselheiro-brunson.md
│   ├── conselheiro-kennedy.md
│   └── conselheiro-robbins.md
└── cerebro-consulta/                  ← persona destilada de cada expert
    ├── daniel-priestley/              ← INDICE.md + persona.md + transcricoes/ (22 vídeos)
    ├── alex-hormozi/persona.md
    ├── grant-cardone/persona.md
    ├── seth-godin/persona.md
    ├── gary-vee/persona.md
    ├── jordan-belfort/persona.md
    ├── russell-brunson/persona.md
    ├── dan-kennedy/persona.md
    └── tony-robbins/persona.md
```

---

## Comandos disponíveis

| Comando | Expert | Especialidade | Modos |
|---------|--------|---------------|-------|
| `/conselheiro-priestley` | Daniel Priestley | Negócio, escala, atenção, posicionamento | consulta · diagnostico · plano · critica |
| `/conselheiro-hormozi` | Alex Hormozi | Oferta, preço, garantia, LTV | consulta · auditoria-oferta · pricing · garantia · ltv |
| `/conselheiro-cardone` | Grant Cardone | Execução comercial 10X, follow-up, fechamento | consulta · auditoria-volume · follow-up · objecao · fechamento · 10x-plan |
| `/conselheiro-godin` | Seth Godin | Posicionamento, SVM, story, purple cow | consulta · posicionamento · svm · story · purple-cow |
| `/conselheiro-gary-vee` | Gary Vaynerchuk | Conteúdo, atomização, personal brand | consulta · cadencia · atomizar · personal-brand · plataforma |
| `/conselheiro-belfort` | Jordan Belfort | Conversão em call, looping, tonality | consulta · tres-tens · loop · tonalidade · high-ticket-close |
| `/conselheiro-brunson` | Russell Brunson | Funil, value ladder, perfect webinar | consulta · value-ladder · webinar · funil · soap-opera · attractive-character |
| `/conselheiro-kennedy` | Dan Kennedy | Direct response, sales letter, premium | consulta · mmm · magnetic · premium · sales-letter · affluent |
| `/conselheiro-robbins` | Tony Robbins | State, six needs, raving fan | consulta · state · needs · raving-fan · success-formula · decisao |

---

## Quando usar cada um

| Situação | Comando |
|----------|---------|
| Travado, sem foco, próximo passo? | `/conselheiro-priestley` (modo `diagnostico`) |
| Plano de 90 dias / trimestre | `/conselheiro-priestley` (modo `plano`) |
| Crítica honesta de landing/oferta | `/conselheiro-priestley` (modo `critica`) |
| Oferta não convence, conversão baixa | `/conselheiro-hormozi` (modo `auditoria-oferta`) |
| Resistência a preço, quero cobrar mais | `/conselheiro-hormozi` (modo `pricing`) |
| Precisa de garantia / risco reverso | `/conselheiro-hormozi` (modo `garantia`) |
| LTV baixo / não escala | `/conselheiro-hormozi` (modo `ltv`) |
| Pipeline vazio, time desiste cedo | `/conselheiro-cardone` (modo `auditoria-volume`) |
| Cadência de follow-up | `/conselheiro-cardone` (modo `follow-up`) |
| "Vou pensar" / "tá caro" / objeção | `/conselheiro-cardone` (modo `objecao`) |
| Não consigo fechar / não peço a venda | `/conselheiro-cardone` (modo `fechamento`) |
| Meta agressiva no trimestre | `/conselheiro-cardone` (modo `10x-plan`) |
| Posicionamento genérico, ICP largo | `/conselheiro-godin` (`posicionamento` ou `svm`) |
| Narrativa fraca, sem mudança clara | `/conselheiro-godin` (modo `story`) |
| Comoditização, preciso ser remarkable | `/conselheiro-godin` (modo `purple-cow`) |
| Posto pouco / inconsistente | `/conselheiro-gary-vee` (modo `cadencia`) |
| 1 conteúdo grande → vários pequenos | `/conselheiro-gary-vee` (modo `atomizar`) |
| Personal brand do founder fraco | `/conselheiro-gary-vee` (modo `personal-brand`) |
| Conversão baixa em call | `/conselheiro-belfort` (modo `tres-tens`) |
| Cliente cai em "vou pensar" na call | `/conselheiro-belfort` (modo `loop`) |
| Soa inseguro / monotono em call | `/conselheiro-belfort` (modo `tonalidade`) |
| Deal high-ticket (>R$ 25K) | `/conselheiro-belfort` (modo `high-ticket-close`) |
| Só 1 oferta, sem ladder | `/conselheiro-brunson` (modo `value-ladder`) |
| Vou rodar webinar de venda | `/conselheiro-brunson` (modo `webinar`) |
| Sem follow-up por email pós-opt-in | `/conselheiro-brunson` (modo `soap-opera`) |
| Drop em página específica do funil | `/conselheiro-brunson` (modo `funil`) |
| Founder invisível / sem rosto | `/conselheiro-brunson` (modo `attractive-character`) |
| Cliente acha caro / parar de competir em preço | `/conselheiro-kennedy` (modo `premium`) |
| Sales letter / landing não converte | `/conselheiro-kennedy` (modo `sales-letter`) |
| Targeting / mensagem / canal errado | `/conselheiro-kennedy` (modo `mmm`) |
| Vendendo pra rico / affluent buyer | `/conselheiro-kennedy` (modo `affluent`) |
| Sequência magnética completa | `/conselheiro-kennedy` (modo `magnetic`) |
| Founder travado / sem energia / overwhelm | `/conselheiro-robbins` (modo `state`) |
| Entender o que motiva o prospect | `/conselheiro-robbins` (modo `needs`) |
| Cliente satisfeito mas não indica | `/conselheiro-robbins` (modo `raving-fan`) |
| Sem clareza de meta / sem feedback loop | `/conselheiro-robbins` (modo `success-formula`) |
| Hedging / análise paralisia | `/conselheiro-robbins` (modo `decisao`) |

---

## Adaptação ao seu contexto

Os commands foram escritos para **falecomigo.ai** (SaaS de atendimento por IA). Para usar em outro contexto:

1. Cada command referencia `${CLAUDE_PLUGIN_ROOT}/cerebro-consulta/<expert>/persona.md` — resolvido automaticamente quando instalado como plugin.
2. Cada command busca `contexto-empresa/CONTEXTO.md` na raiz do projeto do usuário. Crie esse arquivo (template em [SETUP.md](./SETUP.md)) com seu ICP/oferta/preço/métricas.
3. Exemplos aplicados ("ICP corretor de imóveis", "agente IA WhatsApp", etc.) servem de **case-study** — ignore ou adapte mentalmente.

Se preferir uma versão 100% sem menção a "falecomigo", abra os arquivos em `commands/` e `cerebro-consulta/` e faça find/replace.

---

## Combinando conselheiros

Os experts são complementares. Padrões úteis:

- **Lançamento novo:** Godin (posicionamento) → Hormozi (oferta) → Brunson (funil) → Cardone (execução)
- **Conversão baixa em call:** Belfort (tonality + loops) + Hormozi (oferta) + Robbins (state do vendedor)
- **Crescimento de marca:** Gary Vee (volume) + Brunson (attractive character) + Kennedy (sales letters)
- **Travamento estratégico:** Priestley (diagnóstico) → escolher o expert da alavanca prioritária

---

## Material-fonte

- Daniel Priestley: 22 vídeos transcritos em `cerebro-consulta/daniel-priestley/transcricoes/` (~86k palavras)
- Demais experts: persona destilada em `cerebro-consulta/<expert>/persona.md` (mantras, frameworks, lentes mentais)
