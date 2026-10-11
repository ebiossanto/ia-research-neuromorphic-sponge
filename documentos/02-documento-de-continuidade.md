# 02 — Documento de Continuidade do Projeto

**Projeto:** Esponja Neuromórfica / Arquitetura Neuromórfica Fluídica (ANF-1)
**Proponente:** Euzebio Soares Dos Santos
**Versão do documento:** 1.0 · **Data de abertura:** 10/10/2026
**Próxima revisão obrigatória:** ao concluir o Marco M1 (calibração + janela operacional) ou em 10/12/2026, o que ocorrer primeiro.

> Este é o documento vivo do projeto. Ele responde três perguntas sempre que alguém (inclusive o autor, meses depois) abrir o repositório: **de onde viemos, onde estamos e o que acontece agora.** Toda decisão material do projeto deve ser registrada na §4 antes de mudar o rumo do trabalho.

---

## 1. Linhagem do projeto (histórico evolutivo)

| Fase | Data | Documento | O que mudou |
|---|---|---|---|
| 0. Conceito | ≤ out/2026 | *(rascunho "Esponja neuromorfica (1).md" — não localizado)* | Ideia da esponja neuromórfica fluida |
| 1. Visão de sistema | out/2026 | `projeto_cerebro_neuromorfico_hibrido.pdf` | Conectoma da mosca ×1000, scaffold 3D, sono, olhos compostos |
| 2. Formalização | 10/10/2026 | `Plano_de_Pesquisa_e_Protocolo_Celula_Neuromorfica.docx` | **Redução a uma célula falseável (ANF-1)**, H1–H6, protocolo completo, certificados C0–C6, segurança |
| 3. Organização | 10/10/2026 | Este repositório | Revisão crítica, continuidade, desenvolvimento e protocolo em Markdown versionável |

**Moral da história:** o projeto amadureceu exatamente na direção certa — *de uma visão grande e não testável para uma visão grande com um primeiro passo testável*. Qualquer regressão a "construir o cérebro de 25 cm primeiro" é um retrocesso de maturidade.

## 2. Estado atual (em 10/10/2026)

| Dimensão | Situação |
|---|---|
| Estágio | **Formalização e prova de princípio** (Fase F0 — aquisição e instrumentação, ainda não iniciada) |
| Resultado produzido | Dois documentos-fonte + este repositório organizado. **Nenhum dado experimental ainda.** |
| Decisão-chave vigente | Os valores de SET/READ/RESET dos documentos antigos são **hipóteses de varredura**, nunca especificações |
| Infraestrutura | **Não adquirida/qualificada** — é o gargalo atual (ver §6) |
| Riscos abertos | Mecanismo do "sono" não medido; estabilidade eletroquímica da janela de operação desconhecida; ausência de orçamento |
| Autoridade operacional | O protocolo (`04-protocolo-celula-anf-1.md`) — o PDF do CNH é **histórico**, não instrução |

## 3. O que está decidido e não deve ser revisitado sem motivo novo

1. **Primeiro objeto = célula de dois terminais.** Interfaces simples antes de partículas dispersas/hidrogel.
2. **Controles obrigatórios** G0–G4 em qualquer experimento de memória.
3. **Nenhuma tensão fixada por analogia.** A janela é mapeada (voltametria + estabilidade) antes de qualquer escrita.
4. **Conectoma adiado** para fase de rede, como fonte de motivos topológicos reduzidos.
5. **Fibra óptica, olhos compostos e motor adiados** — não são necessários para demonstrar memória física.
6. **"Neuromórfico" só para propriedades medidas.** Nenhuma alegação de cognição, emoção ou consciência.
7. **Ambiente laboratorial com supervisão qualificada.** Nada de execução doméstica.

## 4. Registro de decisões

| Versão | Data | Decisão | Justificativa |
|---|---|---|---|
| 1.0 | 10/10/2026 | Reduzir o primeiro protótipo a uma célula de dois terminais | Maximizar falseabilidade e reduzir variáveis |
| 1.0 | 10/10/2026 | Tratar tensões antigas (+1,5 V/−2,5 V) como hipóteses | A janela depende de materiais, geometria e eletroquímica |
| 1.0 | 10/10/2026 | Adiar conectoma, fibra óptica e motor | Não necessários para demonstrar memória física |
| 1.0 | 10/10/2026 | Priorizar interface simples antes de dispersa | Isola mecanismo e reduz heterogeneidade |
| 1.0 | 10/10/2026 | Organizar o trabalho neste repositório (privado) com revisão crítica | Dar continuidade auditável e permitir colaboração futura |
| 1.0 | 10/10/2026 | Corrigir nome do repositório para `neuromorphic` (inglês, sem erro de digitação) e visibilidade privada | Alcance técnico e privacidade até decisão de divulgação |
| 1.1 | 10/10/2026 | Incorporar ao protocolo em Markdown: tabelas VI-01…VI-14 e VD-01…VD-20, grupos G0–G12, mapa hipóteses × controles e variável primária ΔG_ret (60 s) | Separa explícita entre manipulação, resposta, constante e controle; reduz interpretação prematura de efeitos térmicos/capacitivos como memória |
| 1.2 | 10/10/2026 | Adotar o plano experimental ANF1-EXP-01 (doc 05) como cadeia executável de fases 0–8, com mapa de integração ao protocolo e notas de revisão N-01…N-08 | Converte tabelas estáticas em sequência de decisões com controles, critérios de aprovação e regras de interrupção por fase |
| 1.3 | 10/10/2026 | Adotar os critérios estatísticos ANF1-STAT-01 (doc 06): célula como unidade experimental, modelo misto, δ como limiar de relevância prática, TOST para leitura, Holm/BH para multiplicidade, replicação em 3 lotes | A decisão passa a exigir significância, relevância prática e reprodução simultaneamente; p < 0,05 isolado não certifica nada |
| 1.4 | 10/10/2026 | Adotar o plano de análise ANF1-STAT-02 (doc 07): piloto de 45 células (3 lotes × 5 condições × 3 células), desfecho primário em log-razão, contraste primário G3-P4 vs G3-S, escala de evidência em 4 categorias | Primeiro documento que toma decisões em vez de listar pendências; separa piloto de confirmação com critério de viabilidade e caminho de simulação |

## 5. Pendências abertas (backlog de continuidade)

| ID | Pendência | Prioridade | Bloqueia | Sugestão de resolução |
|---|---|---|---|---|
| P-01 | Localizar o rascunho "Esponja neuromorfica (1).md" citado em [8] ou remover a citação | P1 | Credibilidade bibliográfica | Procurar em backup/e-mail; se não existir, editar o DOCX na próxima versão |
| P-02 | Definir política de propriedade intelectual antes de qualquer publicação | P1 | Artigo/ divulgação | Consulta de NRPIA; considerar depósito provisório antes do primeiro artigo |
| P-03 | Decidir licença de dados (CC-BY 4.0 sugerido) e formato de dados | P2 | Compartilhamento | Adotar HDF5/NWB + sidecar JSON de metadados |
| P-04 | Estimar orçamento e fornecedores da bancada (F0–F2) | P1 | Início da F0 | Lista de materiais no doc de desenvolvimento (DEV-01) |
| P-05 | Avaliação de risco químico/elétrico formal + nome do responsável técnico | P1 | Qualquer ensaio | Modelo padrão de LAB; sem este item, **nenhum ensaio é autorizado** |
| P-06 | Revisar o DOCX para v1.1 incorporando R-01…R-08 da análise **e o adendo v1.1-rascunho do protocolo (tabelas VI/VD, grupos G0–G12, mapa H×controles, variável primária ΔG_ret)** | P2 | — | Publicar v1.1 do plano em DOCX/PDF ao fim do M1 |
| P-07 | Definir operacionalmente τ (Fase 5) e as condições de armazenamento de longo prazo (medição de 24 h) — ver notas N-02/N-03 do doc 05 | P1 | Congelamento do confirmatório | Definir τ no piloto (sugestão: tempo para ΔG_ret cair a 50% do inicial) e congelar |
| P-08 | ~~Especificar o modelo estatístico da análise primária e o contraste primário~~ **RESOLVIDA em 10/10/2026** — doc 06 (ANF1-STAT-01) define modelo misto, contraste primário G3-escrita vs sham, Holm/BH, TOST | P1 | — | ✅ Resolvido (doc 06) |
| P-09 | Resolver as notas estatísticas N-09…N-15 do doc 06 (unidade de p_falha, definição explícita de δ_G, reestimativa amostral cega, árvore de decisão de poder) | P1 | Cálculo de poder e congelamento | §20 do doc 06; N-10 tem consequência direta no tamanho amostral |
| P-10 | Resolver as notas N-16…N-21 do doc 07 (tradução da escala de δ para log-razão; harmonizar §16 e §23; incorporar piloto de 45 células ao DOCX v1.1; congelar condição primária P4; TOST no piloto; nomear os dois shams) | P1 | Congelamento do confirmatório | §26 do doc 07; N-16 é bloqueador do congelamento de δ |

## 6. Gargalo crítico atual

**Infraestrutura e segurança, não ideia.** O próximo passo do projeto não é intelectual — é dispor de: fonte/potenciostato com limite de corrente, ADC com timestamp, sensor térmico sincronizado, contenção secundária e um responsável técnico qualificado (P-05). Enquanto isso não existir, o trabalho produtivo possível é **computacional**: implementar o simulador do modelo e a análise estatística sobre dados sintéticos (DEV-05/DEV-06), que já está planejado e não exige bancada.

## 7. Critérios de continuidade e de descontinuidade do programa

- **Continuar** enquanto houver progresso em pelo menos um certificado C0–C6 por ciclo de 2 meses.
- **Reavaliar escopo** se a interface simples (G3) reprovar em dois lotes independentes mesmo com bancada qualificada — nesse caso, revisar material/geometria antes de considerar abandono.
- **Descontinuar** apenas após: (a) dois lotes reprovados, (b) revisão externa, e (c) registro público dos resultados negativos (compromisso de integridade do projeto).

## 8. Próximos marcos (resumo — detalhes em `03-documento-de-desenvolvimento.md`)

| Marco | Conteúdo | Critério de saída |
|---|---|---|
| **M0** | Formalização + repositório + risco | ✅ Concluído em 10/10/2026 |
| **M1** | Bancada qualificada, G0/G1, janela de leitura | Erro dentro de especificação; Vread candidata identificada; sham sem deriva |
| **M2** | Mapa de escrita + memória (H1) | H1 sustentada em ≥2 lotes; certificados C0–C1 |
| **M3** | Retenção, leitura, reset, endurance | C2–C5 |
| **M4** | Consolidação/sono (H2/H5) + replicação 3 lotes | Relatório confirmatório |
| **M5** | Rede 2×2 → 4×4 e tarefa temporal | Ganho fora da amostra sobre controles |

## 9. Regras de versionamento deste repositório

- Commits em `main`; trabalho experimental futuro em branches `exp/*`, merges via revisão.
- Este documento (`02-continuidade`) deve ser atualizado **no mesmo commit** de qualquer decisão material.
- Tag `v0.x` para estado dos documentos; `v1.0` quando o primeiro relatório confirmatório (M4) existir.
- Documentos originais em `documentos/originais/` são **somente-leitura histórica**: nunca editados, apenas substituídos por nova versão com registro.

---

*Se este documento estiver desatualizado em relação ao código ou aos dados, o documento está errado — corrija-o primeiro.*
