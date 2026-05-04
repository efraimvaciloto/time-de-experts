# SETUP — Adaptando os experts ao seu negócio

Os 9 skills foram desenvolvidos originalmente para a **falecomigo.ai** (SaaS de atendimento por IA, ICP: corretores de imóveis e times comerciais). Os exemplos aplicados nos skills usam esse contexto como case-study — eles servem como **modelo concreto de COMO aplicar cada framework**, não como prescrição rígida.

Para usar com seu próprio negócio, siga 3 passos (≈ 5 minutos).

---

## Passo 1 — Criar seu contexto de empresa

Crie a pasta `contexto-empresa/` na raiz com **um único arquivo** descrevendo seu negócio:

```
contexto-empresa/
└── CONTEXTO.md
```

### Template de `CONTEXTO.md`

```markdown
# Contexto da Empresa

## Identidade
- **Nome:** [nome da empresa]
- **O que vende:** [produto/serviço em 1 frase]
- **Modelo de receita:** [SaaS recorrente / curso / serviço / produto físico / etc.]
- **Ticket médio:** R$ [valor]

## ICP (Cliente Ideal)
- **Perfil:** [ex: corretores autônomos com 30+ leads/mês]
- **Dor principal:** [o que dói tanto que paga pra resolver]
- **Onde encontra:** [Instagram, LinkedIn, indicação, busca orgânica, etc.]

## Oferta atual
- **O que entrego:** [bullets]
- **Preço:** [R$ X / mês ou R$ X único]
- **Garantia:** [nenhuma / 7 dias / 30 dias / etc.]

## Métricas atuais (se tiver)
- **Conversão lead → cliente:** X%
- **LTV:** R$ X
- **CAC:** R$ X
- **Churn mensal:** X%

## Funil atual
[descreva em 3-5 linhas: como o lead chega → o que acontece → como vira cliente]

## Travamento atual
[1 frase do que tá te impedindo de crescer agora]
```

Esse arquivo vira o **input padrão** que você cola junto com toda invocação dos conselheiros.

---

## Passo 2 — Como invocar

Os skills aceitam `falecomigo.ai` nas referências como exemplo. Quando você invocar, **substitua mentalmente** ou seja explícito no prompt:

### ❌ Sem contexto
```
/conselheiro-hormozi modo: auditoria-oferta
```

### ✅ Com contexto
```
/conselheiro-hormozi modo: auditoria-oferta

Empresa: [seu nome]
ICP: [seu ICP]
Oferta: [descrição]
Preço: R$ [valor]
Garantia: [...]
Conversão atual: [X%]

Pergunta: [seu travamento]
```

Ou, com `contexto-empresa/CONTEXTO.md` criado, simplesmente:

```
/conselheiro-hormozi modo: auditoria-oferta. Use contexto-empresa/CONTEXTO.md.
Conversão de check-out caiu 40% no último mês — o que auditar primeiro?
```

---

## Passo 3 — (Opcional) Sanitizar referências

Se quiser remover **todas** as menções a "falecomigo.ai" dos skills (deixá-los 100% genéricos), rode:

```bash
cd experts/
find skills/ cerebro-consulta/ -type f -name "*.md" -exec \
  sed -i '' 's/falecomigo\.ai/{sua_empresa}/g; s/falecomigo/{sua_empresa}/g' {} +
```

> ⚠️ **Atenção:** isso quebra os exemplos aplicados ("Aplicado à falecomigo.ai") — eles ficam com `{sua_empresa}` sem substituição real. Recomenda-se manter como case-study e adaptar mentalmente, em vez de sanitizar.

---

## Como o Claude descobre os skills

O Claude Code carrega skills automaticamente de:

1. `~/.claude/skills/` (global, todos os projetos)
2. `<projeto>/.claude/skills/` (local)
3. `<projeto>/skills/` (com referência no `CLAUDE.md`)

A forma mais simples — **clone este repo e copie/symlinque** os skills:

```bash
# Opção A: copiar (cada projeto fica com a sua versão)
cp -r experts/skills/* ~/seu-projeto/.claude/skills/

# Opção B: symlink global (todos os projetos compartilham)
ln -s "$(pwd)/experts/skills/"*.md ~/.claude/skills/
```

Depois reinicie o Claude Code e os comandos `/conselheiro-*` aparecerão.

---

## Onde ficam as personas (material-fonte)

A pasta `cerebro-consulta/<expert>/persona.md` é **lida pelo skill em runtime** — o conselheiro consulta a destilação dos mantras/frameworks de cada expert pra fundamentar a resposta.

**Não delete** essas pastas. Se você reorganizar, atualize os caminhos nos arquivos `skills/conselheiro-*.md` (busque por `cerebro-consulta`).

---

## Suporte

- Bugs / dúvidas: abra issue no repo
- Customização avançada: crie skills derivados em `skills/<seu-skill>.md`

---

**Pronto.** Em 5 minutos você tem 9 conselheiros estratégicos rodando em qualquer projeto.
