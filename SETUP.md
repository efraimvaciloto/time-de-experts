# SETUP — Adaptando os experts ao seu negócio

Os 9 comandos foram desenvolvidos originalmente para **falecomigo.ai** (SaaS de atendimento por IA, ICP: corretores e times comerciais). Os exemplos aplicados nos comandos usam esse contexto como **case-study** — eles servem como modelo concreto de COMO aplicar cada framework, não como prescrição rígida.

Para usar com seu próprio negócio, siga 2 passos (≈ 5 minutos).

---

## Passo 1 — Instalar o plugin

### Opção A: Marketplace local

Coloque a pasta `experts/` em qualquer diretório acessível e rode no Claude Code:

```
/plugin marketplace add /caminho/absoluto/para/experts
/plugin install experts@experts
```

### Opção B: Instalação manual

```bash
mkdir -p ~/.claude/commands
cp experts/commands/*.md ~/.claude/commands/
```

> **Atenção:** na Opção B, o `${CLAUDE_PLUGIN_ROOT}` referenciado nos commands pode não resolver. Edite cada arquivo e troque `${CLAUDE_PLUGIN_ROOT}/cerebro-consulta/...` pelo caminho absoluto onde você deixou a pasta `cerebro-consulta/`.

Após instalar, os comandos `/conselheiro-*` aparecem no Claude Code.

---

## Passo 2 — Criar `contexto-empresa/CONTEXTO.md`

Os comandos buscam automaticamente um arquivo `contexto-empresa/CONTEXTO.md` na raiz do projeto onde você está trabalhando. Crie esse arquivo no seu projeto:

```
seu-projeto/
└── contexto-empresa/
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

Sem esse arquivo, o conselheiro vai pedir os dados-chave inline antes de responder.

---

## Como invocar

### Sem contexto pré-configurado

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

### Com `contexto-empresa/CONTEXTO.md` criado

```
/conselheiro-hormozi modo: auditoria-oferta

Conversão de check-out caiu 40% no último mês — o que auditar primeiro?
```

O conselheiro vai ler `CONTEXTO.md` automaticamente.

---

## Sobre os exemplos "falecomigo.ai"

Vários exemplos nos commands citam **falecomigo.ai** como case-study. Eles servem para mostrar como aplicar o framework concretamente. **Adapte mentalmente** trocando ICP, oferta, preço pelos seus.

Se quiser uma versão 100% sem menção a "falecomigo", abra os arquivos em `commands/` e `cerebro-consulta/` e faça find/replace. Atenção: isso quebra a cohesão dos exemplos aplicados.

---

## Onde ficam as personas (material-fonte)

A pasta `cerebro-consulta/<expert>/persona.md` é **lida pelo command em runtime** — o conselheiro consulta a destilação dos mantras e frameworks de cada expert pra fundamentar a resposta.

**Não delete** essas pastas. Se você reorganizar, atualize os caminhos nos arquivos `commands/conselheiro-*.md` (busque por `cerebro-consulta`).

---

## Suporte

- Bugs / dúvidas: abra issue no repo
- Customização avançada: crie commands derivados em `commands/<seu-comando>.md`

---

**Pronto.** Em 5 minutos você tem 9 conselheiros estratégicos rodando em qualquer projeto.
