# 03 — Documento de Desenvolvimento

**Projeto:** Esponja Neuromórfica / ANF-1 · **Versão:** 1.0 · **Data:** 10/10/2026
**Função deste documento:** traduzir o plano de pesquisa (que responde *o que testar*) em um plano de construção (que responde *o que fazer, em que ordem, com qual critério de pronto*).

> Relacionamentos: a **ideia** está no `README.md`; a **crítica** em `01-analise-e-revisao.md`; o **estado e decisões** em `02-documento-de-continuidade.md`; o **protocolo laboratorial** em `04-protocolo-celula-anf-1.md`.

---

## 1. Arquitetura técnica em três camadas

```
┌────────────────────────────────────────────────────────────┐
│ CAMADA 3 — SISTEMA (fase futura, após M5)                  │
│ Módulos regionais no scaffold 3D · sono cíclico · sensores │
│ Topologia: motivos reduzidos do conectoma FlyWire [4,5]    │
├────────────────────────────────────────────────────────────┤
│ CAMADA 2 — REDE (M5)                                       │
│ Matriz 2×2 → 4×4 de células · endereçamento · tarefa       │
│ temporal simples · controles sem plasticidade              │
├────────────────────────────────────────────────────────────┤
│ CAMADA 1 — CÉLULA (M1–M4) ← FOCO ATUAL                    │
│ Interface metal líquido (gálio) + eletrólito confinado     │
│ Dois terminais + sensor térmico · montagem intercambiável  │
├────────────────────────────────────────────────────────────┤
│ CAMADA TRANSVERSAL — AQUISIÇÃO E ANÁLISE (M1 em diante)    │
│ Firmware/script de estímulo · ADC + timestamp · schema de  │
│ dados · hashes SHA-256 · análise estatística · simulador   │
└────────────────────────────────────────────────────────────┘
```

**Regra de arquitetura:** nada da Camada 3 entra no laboratório antes que a Camada 1 tenha certificados aprovados. A Camada Transversal é construída **em paralelo** e é o trabalho que pode começar sem bancada.

## 2. Roadmap por marcos

| Marco | Fases do plano | Escopo de construção | Critério de pronto (Definition of Done) | Pré-requisitos |
|---|---|---|---|---|
| **M0** Formalização | — | Reorganização do trabalho, revisão crítica, repositório | Documentos versionados e publicados (privado) | — |
| **M1** Bancada + leitura | F0, Etapa A–C | Qualificação de instrumentos; G0/G1; montagem G2/G3 piloto; escada de leitura | Erro de medição dentro de spec; ensaio sham sem deriva; **Vread candidata** com deriva <5% após 100 leituras | P-04 orçamento; P-05 avaliação de risco |
| **M2** Escrita + memória | Etapa D, Fase F2 | Grade amplitude×duração×pulsos; comparação de 7 modelos | **H1 sustentada** em ≥2 lotes; certificados C0–C1 | M1 |
| **M3** Retenção/reset | Etapa E–G, Fase F3 | Curvas de retenção; protocolos de reset; blocos de endurance | Certificados C2–C5; modelos de decaimento ajustados | M2 |
| **M4** Sono + replicação | Etapa H, Fases F4 | Dose–retenção; seletividade S; 3 lotes independentes | H2/H5 decididas; **relatório confirmatório** | M3 |
| **M5** Rede | Fase F5 | Módulo 2×2 (endereçamento, interferência) → 4×4; tarefa temporal | Ganho fora da amostra sobre G0/G1-like e sobre controle sem plasticidade | M4 + C0–C3, C5, C6 |
| **M6** Sistema | Camada 3 | Scaffold 3D, sono de sistema, sensores ópticos | Decisão de continuidade documentada | M5 com margem clara |

## 3. Backlog de desenvolvimento (ações concretas)

| ID | Tarefa | Entregável | Marco | Sem bancada? |
|---|---|---|---|---|
| DEV-01 | Lista de materiais e fornecedores com orçamento (fonte/potenciostato, ADC, térmico, EGaIn/gralistan, eletrodos, sal, vidraria, scaffold) | Planilha + cotações | M1 | ✅ |
| DEV-02 | Avaliação de risco químico/elétrico formal + responsável técnico nomeado | Documento assinado, matriz de risco | M1 | ✅ |
| DEV-03 | Especificação do firmware/script de estímulo (limites de corrente/carga, logs, shutdown) | Repositório de código + spec | M1 | ✅ |
| DEV-04 | Schema de dados e pipeline de hashes (campos da §8.9 do protocolo; HDF5/NWB + JSON sidecar) | Módulo Python `anf_data` com testes | M1 | ✅ |
| DEV-05 | **Simulador** dos modelos concorrentes (resistor, RC, RC+deriva, térmico, memristor 1 estado, 2 estados, barreira) | `anf_sim` + figuras de curvas sintéticas | M1–M2 | ✅ |
| DEV-06 | Pipeline de análise estatística conforme doc 06 (ANF1-STAT-01): modelo misto com lote/célula aleatórios, TOST, Holm/BH, intervalos exatos de falha, simulação de poder — ver P-08/P-09 | `anf_analysis` reproduzível sobre dados sintéticos | M2 | ✅ |
| DEV-07 | Adicionar modelo com **barreira/bloqueio** (retenção finita) aos concorrentes (ver revisão §3.7) | Implementação em `anf_sim` | M2 | ✅ |
| DEV-08 | CAD da célula: geometria, vedação, bandeja secundária, versão para interface simples e para gelificada | Arquivos STEP/STL + manual de montagem | M1–M4 | ✅ |
| DEV-09 | Extração de motivos topológicos reduzidos do FlyWire (graus, modularidade, caminhos curtos de lobos ópticos) | Dataset + figura + notas | M5 | ✅ |
| DEV-10 | Protocolo da tarefa temporal da rede 4×4 + controles | Pré-registro do experimento de rede | M5 | ✅ |
| DEV-11 | Política de PI e licença de dados (P-02/P-03) | Nota decidida no registro de decisões | M1 | ✅ |
| DEV-12 | Script de simulação de poder do modelo misto + reestimativa amostral cega (doc 06 §13, N-12/N-13) | `anf_power` com curva poder × n e regra de decisão pré-especificada | M1 (após piloto) | ✅ |

## 4. Métricas de engenharia a definir (hoje vazias — preencher em M5)

| Métrica | Definição provisional | Alvo mínimo |
|---|---|---|
| Latência de propagação por câmera/módulo | Tempo comando → resposta medido no scaffold | A definir após M4 (depende da janela medida) |
| Interferência inter-câmera | Efeito de estímulo em módulo vizinho (% da resposta própria) | < 10% da resposta própria |
| Densidade de conexões por microcâmaras | Sinapses equivalentes por cm³ de scaffold | A definir |
| Estabilidade do sono | Seletividade S com IC excluindo 1 (reaproveita métrica do protocolo) | S > 1 com IC 95% |

## 5. Estrutura técnica do repositório (alvo para quando o código existir)

```
.
├── README.md
├── documentos/                  ← documentação (existe hoje)
├── hardware/                    ← DEV-08: CAD, manuais de montagem
├── firmware/                    ← DEV-03: aquisição e estímulo
├── software/
│   ├── anf_data/                ← DEV-04: schema, leitura, hashes
│   ├── anf_sim/                 ← DEV-05/07: modelos e simulador
│   └── anf_analysis/            ← DEV-06: estatística e figuras
├── dados/                       ← somente-metadados; dados brutos fora do git (hashes aqui)
└── .github/workflows/           ← testes automáticos e reprodutibilidade
```

**Convenções:** Python 3.12+, `pyproject.toml`, testes com `pytest`, dados brutos nunca versionados (apenas `device_id` + `protocol_hash` + `raw_file_hash`), cada ensaio gera um diretório `ANF1-AAAA-MM-DD-Lxx-Cxx/`.

## 6. Critérios de qualidade por camada de software

- **aquisição:** nunca aplicar estímulo sem limite de corrente/carga programado; timestamp monotônico; falha de gravação = parada.
- **dados:** arquivo bruto é *write-once*; qualquer correção gera arquivo novo com hash apontando ao original.
- **análise:** todo número publicado reproduzível por um comando (`make figs`); separação treino/teste **por célula e por lote**.
- **modelos:** modelo simples (RC) é obrigatório no benchmark — se ele vencer, a memória é aparente e o resultado é negativo (e publicado).

## 7. Gestão de riscos de desenvolvimento

| Risco | Impacto | Mitigação |
|---|---|---|
| Bancada mais cara/complexa que o previsto | Atrasa M1 | DEV-01 com 3 alternativas de instrumento; começar pela faixa de corrente mais estreita |
| M1 descobre que a interface simples não chaveia | Replaneja material | Portão de decisão explícito: mudar geometria/material antes de culpar o conceito; registrar como resultado negativo |
| dispersão entre células alta (CV > 30%) | Impede certificação | Modelo hierárquico por lote já previsto; padronizar montagem (DEV-08) |
| Deriva de longo prazo confunde retenção | Falsa memória | Sham obrigatório, compensação térmica, controle RC na mesma sessão |
| Perda de motivação entre marcos | Projeto morre no papel | Cada marco fecha com **artefato versionado** (relatório, dataset, CAD) — o repositório é a memória externa |

## 8. Relação com o protocolo (ver `04-protocolo-celula-anf-1.md`)

O protocolo define **o que medir e quando parar**; o plano experimental ANF1-EXP-01 (doc 05) define **a cadeia executável de fases 0–8** com controles, critérios de aprovação e interrupção por fase; este documento define **o que construir e em que ordem**. Conflitos são resolvidos a favor do protocolo — exceto quando a segurança ou a reprodutibilidade estiverem em jogo, caso em que o registro de decisões é atualizado antes.

---

*Este documento deve ser reescrito a cada milestone concluído, preservando as versões anteriores via histórico do git.*
