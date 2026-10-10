# 01 — Análise e Revisão Crítica dos Documentos Originais

**Objeto da revisão:**
- `originais/projeto_cerebro_neuromorfico_hibrido.pdf` — "Projeto Cérebro Neuromórfico Híbrido (CNH)", outubro de 2026.
- `originais/Plano_de_Pesquisa_e_Protocolo_Celula_Neuromorfica.docx` — "Plano de Pesquisa Formal ANF-1", v1.0, 10/10/2026.

**Natureza desta revisão:** análise editorial e técnica de consistência, completude e falseabilidade. Nenhum dado experimental foi produzido; as observações abaixo tratam da *qualidade das alegações e do desenho do programa*, não da validação física dos fenômenos.

---

## 1. Veredicto sintético

| Documento | Papel no programa | Maturidade |
|---|---|---|
| CNH (PDF) | **Visão de longo prazo** — define o destino (rede baseada em conectoma, esponja 3D, sono, olhos compostos) | Concepção: criativo, porém sem critérios de teste |
| ANF-1 (DOCX) | **Estratégia de de-risking** — reduz a visão a uma célula falseável com portões de decisão | Formalização: robusto, falseável e seguro |

**Conclusão central:** os documentos não estão em conflito — estão em **níveis de abstração diferentes e corretamente encadeados**. O ANF-1 é a descida do CNH à terra da experimentação. A organização proposta neste repositório mantém essa relação explícita: o CNH responde *"para onde vamos"*; o ANF-1 responde *"como sabemos, com honestidade, que podemos continuar"*.

---

## 2. Pontos fortes

### 2.1 Do CNH (visão)
- **Identifica corretamente os três problemas de engenharia fundamentais** de um sistema físico grande: latência de propagação, colapso estrutural ("efeito gelatina") e curtos-circuitos caóticos em meio condutor — e propõe soluções de arquitetura plausíveis para cada um (clusters regionais, *scaffold* rígido, conexões de pequeno mundo confinadas).
- **Introduz o ciclo de sono como requisito de sistema**, antecipando um problema real de memristores e sistemas plásticos: saturação e perda de dinâmica.
- **Escolhe a topologia certa:** usar o conectoma aberto da mosca como *blueprint* em vez de inventar conexões do zero.

### 2.2 Do ANF-1 (plano de pesquisa)
- **Redução disciplinar da ambição:** o primeiro objeto não é um cérebro, é uma célula de dois terminais. Isso multiplica a chance de produzir conhecimento útil.
- **Separação explícita entre replicação de princípio e formulação dispersa/hidrogel** — evita o erro clássico de testar cinco hipóteses de material de uma vez.
- **Controles bem escolhidos (G0–G4):** resistor comercial, RC, eletrólito sem metal líquido, célula completa e variante gelificada. É exatamente o conjunto necessário para distinguir memória real de capacitância, deriva e efeito térmico.
- **Certificados C0–C6 e regras de parada S1–S6** transformam opinião em critério; a publicação de resultados negativos é assumida como produto do projeto.
- **Honestidade epistêmica exemplar:** trata as tensões antigas (+1,5 V / −2,5 V) como *hipóteses de varredura*, não como especificação — e ancora a cautela na referência correta (1,23 V é referência termodinâmica, não limite operacional universal).
- **Segurança integrada ao protocolo,** não como anexo: contenção secundária, limites programados, checklist de energização e descarte institucional.

---

## 3. Pontos de atenção e inconsistências

### 3.1 Escala: o CNH pede o que o ANF-1 declara inviável (GRAU: médio — resolúvel por narrativa)
O CNH propõe 50 milhões de sinapses físicas num bloco de 25 cm. O ANF-1 declara, corretamente, que essa escala é "incompatível com uma réplica física inicial". **Risco:** um leitor que veja apenas o CNH conclui que o projeto promete algo que o próprio plano descarta.
**Recomendação:** toda apresentação do projeto deve usar a **estratégia em três degraus** (célula → 2×2/4×4 → módulos regionais). O conectoma entra como *fonte de motivos topológicos reduzidos*, nunca como requisito de escala. *(Adotado no README deste repositório.)*

### 3.2 Referência a documento inexistente (GRAU: alto — correção imediata)
O item [8] das referências do ANF-1 cita o arquivo **"Esponja neuromorfica (1).md"**, que **não existe** na pasta do projeto. Trata-se, muito provavelmente, do rascunho de onde o CNH foi exportado.
**Recomendação:** localizar o arquivo e adicioná-lo a `documentos/originais/`, ou remover a citação. *(Registrado como pendência P1 no documento de continuidade.)*

### 3.3 Referências duplicadas (GRAU: baixo — correção editorial)
Os itens [1] e [2] apontam para o **mesmo trabalho** (Pershin et al., arXiv:2508.15950) com descrições ligeiramente distintas; o item [3] é uma terceira descrição do mesmo fenômeno. Num documento destinado a pré-registro, isso enfraquece a credibilidade bibliográfica.
**Recomendação:** consolidar em uma entrada com todos os identificadores (DOI + arXiv). *(Corrigido nas referências do README.)*

### 3.4 Alegações mecanísticas do CNH sem suporte citado (GRAU: médio — requer citação ou descarte)
O CNH afirma que: (a) frequências altas de luz "geram atração das partículas metálicas no gel"; (b) o pulso CA "agita nanopartículas, desfazendo conexões fracas preservando as fortes"; (c) a descarga aterrama "cargas estáticas no gel isolante". Esses mecanismos são fisicamente *concebíveis* (eletrocinética AC, forças dielétricas, efeito electro-rreológico), mas **não estão referenciados** e a direção causal do item (a) é duvidosa: luz não atrai partículas metálicas por si; o efeito plausível é fotoelétrico/fototérmico ou conversão luz→spike→campo elétrico.
**Recomendação:** ou vincular cada mecanismo à literatura correspondente, ou reenunciar como *hipóteses de engenharia a serem medidas* — exatamente como o ANF-1 faz com H1–H6. *(Feito: H2/H5 cobrem o sono; a parte óptica foi adiada para fase posterior.)*

### 3.5 Silêncio do CNH sobre segurança (GRAU: alto — já mitigado)
O CNH descreve síntese de hidrogel com nanopartículas de gálio, fiação e corrente sem **nenhuma** menção a risco químico, elétrico ou descarte. O ANF-1 corrige isso.
**Recomendação:** o CNH deve ser lido hoje apenas como documento histórico; a autoridade operacional é o protocolo ANF-1. *(Adotado: `originais/` é explicitamente "fonte histórica".)*

### 3.6 Ausência de métrica no CNH (GRAU: médio)
Nenhum critério quantitativo no CNH diz *quando* o "sono" funcionou, *quando* a esponja está "plástica" ou *qual* latência é aceitável. Sem métrica, nenhum dos três mecanismos é testável.
**Recomendação:** a métrica do sono já existe no ANF-1 (seletividade **S** = perda proporcional fraca ÷ perda proporcional forte, com intervalo de confiança excluindo 1). Para latência e interferência inter-câmera, o documento de desenvolvimento define métricas a preencher na fase de rede (ver `03-documento-de-desenvolvimento.md`, §4).

### 3.7 Derivação matemática do modelo ANF-1 precisa de cuidado (GRAU: baixo — nota para implementação)
A dinâmica proposta `dx/dt = α S+(V−θset)(1−x) − β S−(−V−θreset)x − λx + η(t)` é um bom modelo de trabalho, mas o termo de decaimento `−λx` torna o estado 0 um atrator assintótico: **retenção infinita exige λ→0 ou um mecanismo de bloqueio não representado**. É aceitável num modelo de primeira ordem, desde que a comparação com modelos concorrentes (incluindo de dois estados) seja levada a sério — o plano já prevê isso.
**Recomendação:** incluir explicitamente um modelo alternativo com barreira/bloqueio (ex.: `λ_eff = λ·e^{−c/x}` ou modelo de dois estados) na lista de concorrentes. *(Registrado como backlog em `03-documento-de-desenvolvimento.md`, item DEV-07.)*

---

## 4. Lacunas não endereçadas por nenhum dos dois documentos

1. **Custo e obtenção de materiais:** EGaIn/galinstan de grau apropriado, eletrodos, sal aquoso e scaffold 3D não têm orçamento estimado nem fornecedor indicado.
2. **Propriedade intelectual:** não há decisão sobre patentear antes de publicar. Recomendação padrão: **definir a política antes do primeiro artigo**; o protocolo já congela dados e hashes, o que ajuda a provar anterioridade.
3. **Critérios de parada do programa** (não da célula): o ANF-1 define quando a célula reprova, mas não define em que ponto o *projeto inteiro* é descontinuado. Recomendação: adotar "duas reprovações consecutivas em lotes independentes com interface simples aprovada em laboratório externo" como critério de reavaliação de escopo.
4. **Plano de publicação e dados:** o ANF-1 prevê dataset e artigo, mas sem decisão de repositório, licença de dados (CC-BY? CC0?) e formato (recommendado: NWB ou HDF5 com sidecar JSON de metadados). Este repositório GitHub é o primeiro passo.

---

## 5. Recomendações priorizadas

| ID | Recomendação | Prioridade | Status |
|---|---|---|---|
| R-01 | Encadear CNH (visão) → ANF-1 (prova) em toda apresentação | P1 | ✅ Adotado no README |
| R-02 | Resolver a referência ao arquivo ausente "Esponja neuromorfica (1).md" | P1 | ⬜ Pendente (ver continuidade, item P-01) |
| R-03 | Consolidar referências duplicadas [1–3] | P2 | ✅ Corrigido no README |
| R-04 | Referenciar ou reenunciar mecanismos do CNH como hipóteses | P2 | ✅ Reenunciado |
| R-05 | Adotar o ANF-1 como única autoridade operacional (segurança) | P1 | ✅ Adotado |
| R-06 | Adicionar modelo de barreira/bloqueio aos concorrentes | P2 | ⬜ Backlog DEV-07 |
| R-07 | Definir política de PI e licença de dados antes da publicação | P1 | ⬜ Pendente (P-03) |
| R-08 | Estimar orçamento e fornecedores da bancada F0–F2 | P1 | ⬜ Backlog DEV-01 |

---

## 6. O que esta revisão **não** faz

- Não valida experimentalmente nenhuma alegação física (chaveamento de EGaIn, seletividade do sono, estabilidade do hidrogel).
- Não substitui avaliação de risco químico/elétrico por pessoa qualificada.
- Não revisa a literatura além das referências trazidas pelos documentos originais.

*Revisão conduzida em 10/10/2026 sobre as versões originais preservadas em `documentos/originais/`. Toda nova versão dos documentos-fonte exige nova revisão.*
