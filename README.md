# Gestão de Caixa e Capital de Giro — Parecer Executivo

Dashboard interativo de análise de ciclo operacional, ciclo financeiro e necessidade de capital de giro (NCG) de quatro empresas.

**Ver publicado:** https://SEU-USUARIO.github.io/gestao-caixa-grupo02/

## O que contém

- Cálculo de Ciclo Operacional (PME + PMR) e Ciclo Financeiro (CO − PMP)
- Semáforo de risco por faixa de ciclo financeiro
- NCG estimada versus caixa inicial disponível
- Margem bruta implícita (compras ÷ vendas) como filtro de elegibilidade a crédito
- Diagnóstico individual por empresa e plano de ação de 90 dias
- Estrutura de planilha e fórmulas para replicação em Excel

## Metodologia

```
Ciclo Operacional = PME + PMR
Ciclo Financeiro  = Ciclo Operacional − PMP
Vendas diárias    = Vendas médias mensais ÷ 30
NCG estimada      = Ciclo Financeiro × Vendas diárias
Gap de caixa      = Caixa inicial − NCG estimada
```

Faixas de semáforo: 🟢 até 10 dias · 🟡 11 a 30 · 🟠 31 a 60 · 🔴 acima de 60.

## Stack

HTML, CSS e JavaScript puros, em arquivo único. Sem dependências, sem build.

## Publicação (GitHub Pages)

1. Criar repositório público
2. Subir o `index.html`
3. Settings → Pages → Source: *Deploy from a branch* → Branch: `main` → `/ (root)` → Save

## Aviso

Parecer elaborado com apoio de inteligência artificial sobre dados fictícios de exercício acadêmico, com o objetivo de apoiar o processo de aprendizagem. Os cálculos e interpretações devem ser analisados criticamente e validados pelos responsáveis pela análise.

---

MBA Analista Financeiro Empresarial · Grupo 02 · 2026
