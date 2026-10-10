# 05 — Plano Experimental ANF1-EXP-01

> **Validação de memória física em célula neuromórfica fluida de dois terminais**

| Campo | Valor |
|---|---|
| **Código** | ANF1-EXP-01 |
| **Versão** | 1.0 (transcrição de trabalho — v1.1-rascunho) |
| **Responsável** | Euzebio Soares Dos Santos |
| **Natureza** | Estudo experimental exploratório seguido de confirmação independente |
| **Objeto experimental** | Célula eletroquímica confinada com interface condutiva reconfigurável |
| **Resultado esperado** | Determinar se a célula apresenta memória elétrica reproduzível que não seja explicada apenas por resistência, capacitância, aquecimento ou deriva eletroquímica |

> ⚠️ **Condição de segurança:** este experimento deve ser conduzido em infraestrutura laboratorial, com avaliação de risco químico e elétrico, limitação de corrente, monitoramento térmico, contenção secundária e supervisão qualificada. Regras de parada: ver §18 e o protocolo (`04-protocolo-celula-anf-1.md` §8).

---

## 1. Pergunta experimental

Uma célula fluídica de dois terminais apresenta mudança persistente e reversível de condutância, dependente do histórico dos estímulos elétricos, que supere os controles resistor, RC e eletrólito sem material ativo?

## 2. Hipóteses

**H1 (experimental):** a aplicação de pulsos elétricos produzirá uma alteração mensurável da condutância da célula. Essa alteração permanecerá após a retirada do estímulo e dependerá da sequência anteriormente aplicada.

**H0 (nula):** as alterações observadas serão explicadas por resistência comum; carga e descarga capacitiva; aquecimento; polarização transitória dos eletrodos; deriva química; ruído instrumental; ou mudanças irreversíveis decorrentes de dano.

## 3. Variável primária

Mudança relativa de condutância retida:

$$\Delta G_{\mathrm{ret}}(t) = \frac{G(t) - G_{\mathrm{base}}}{G_{\mathrm{base}}}$$

onde $G_{\mathrm{base}}$ é a condutância anterior ao estímulo; $G(t)$ é a condutância medida após um período de retenção; $t$ é o tempo decorrido desde o último pulso de escrita.

**Desfecho primário do estudo confirmatório:** $\Delta G_{\mathrm{ret}}(60\,\mathrm{s})$. As medições em outros tempos são desfechos secundários.

## 4. Variáveis secundárias

Corrente durante os estímulos · condutância antes e depois dos estímulos · área e formato da curva corrente-tensão · tempo de chaveamento · retenção em diferentes intervalos · energia por transição · carga elétrica transferida · deriva causada pela leitura · recuperação após reset · duração da célula em ciclos · variação entre ciclos · variação entre células · variação entre lotes · temperatura da célula · alteração de pH, quando tecnicamente aplicável · presença de bolhas, vazamentos ou alterações visuais.

> *(Correspondência operacional detalhada: tabela VI-01…VI-14 e VD-01…VD-02 do protocolo §2.1–§2.2.)*

## 5. Estrutura geral do estudo

### Parte A — estudo-piloto

Objetivos: validar instrumentos; identificar a região segura de operação; estimar o ruído; localizar possíveis regiões de leitura, escrita e reset; verificar a viabilidade da célula; estimar a variabilidade para calcular o tamanho do estudo confirmatório.

Amostragem inicial: controles eletrônicos com pelo menos 3 repetições completas; controles eletroquímicos com 3 células; células experimentais com 3 células por configuração. **Nenhuma conclusão definitiva será baseada apenas no piloto.**

### Parte B — estudo confirmatório

3 lotes independentes; pelo menos 5 células experimentais por lote; total inicial de 15 células na condição escolhida; controles executados no mesmo período; ordem de testes randomizada; análise pré-registrada; parâmetros congelados antes da coleta confirmatória.

O tamanho final deve ser recalculado com a variabilidade observada no piloto.

## 6. Grupos experimentais

| Grupo | Configuração | Finalidade | Resultado esperado |
|---|---|---|---|
| **G0** | Resistor comercial | Verificar a linearidade do sistema de aquisição | Relação aproximadamente linear V–I, sem retenção e sem dependência relevante do histórico |
| **G1** | Circuito RC | Representar memória aparente por carga/descarga capacitiva | Relaxação previsível pela constante de tempo, sem retenção persistente |
| **G2** | Célula sem material ativo (eletrólito + eletrodos) | Medir condução iônica, polarização de eletrodos, deriva química, capacitância da célula e alterações causadas somente pelo eletrólito | Resposta do meio sem o mecanismo metálico proposto |
| **G3** | Célula interfacial completa | Testar a hipótese principal com interface simples, observável e confinada | **Grupo experimental principal** |
| **G4** | Célula gelificada ou com material disperso | Testar a configuração original da "esponja neuromórfica" | Memória comparável ou superior a G3 |

**Pré-condições para executar G4:** G3 operacional; janela de leitura determinada; mecanismos básicos de mudança conhecidos; G0, G1 e G2 concluídos.

> **Nota de integração:** os controles complementares descritos nominalmente nas fases abaixo (célula sem pulso de escrita, pulso sham, mesma energia com forma de onda diferente, controle térmico, estados fraco/forte com e sem protocolo offline) correspondem aos grupos **G5–G12** do protocolo §3.1. Ver mapa de integração ao final.

## 7. Randomização e identificação

Cada célula receberá o código `ANF1-AAAA-MM-DD-Lxx-Cxx` (ex.: `ANF1-2026-10-10-L02-C04`, onde L02 = lote 2 e C04 = célula 4).

A sequência das condições será gerada antes do experimento. Sempre que tecnicamente possível, a pessoa que analisar os dados receberá somente os códigos, sem conhecer imediatamente o grupo experimental.

## 8. Fase 0 — qualificação dos instrumentos

**Objetivo:** confirmar que o sistema consegue aplicar e medir corretamente os sinais antes de testar uma célula.

**Procedimento:** conectar o resistor G0 e aplicar a sequência de leitura prevista; registrar tensão comandada, tensão medida e corrente; calcular a resistência observada e comparar com a referência do componente; repetir com pelo menos dois valores de resistência; conectar o circuito G1, aplicar pulsos com diferentes durações e estimar a constante de tempo observada; comparar com o valor esperado; executar um teste sham registrando dados sem aplicar estímulo à amostra.

**Critério de aprovação:** não haver saturação; ruído caracterizado; resistência medida compatível com a referência; constante de tempo RC recuperável; *timestamps* sincronizados; cálculo de energia funcionando; arquivos salvos sem perda de dados.

**Critério de reprovação:** não avançar se houver saturação do conversor; a corrente calculada divergir sistematicamente; os comandos não coincidirem temporalmente com os dados; o ruído impedir a identificação do resistor ou do RC.

## 9. Fase 1 — qualificação da célula

**Objetivo:** verificar se a célula está corretamente montada e se apresenta estabilidade mínima antes dos estímulos.

**Procedimento:** registrar identificação, lote e composição; fotografar a célula vazia e após o preenchimento; medir dimensões e distância entre eletrodos; verificar a vedação; colocar em contenção secundária; conectar o sensor de temperatura; verificar continuidade e isolamento; aguardar o período padronizado de estabilização; registrar pelo menos 60 segundos sem estímulo; aplicar leituras de amplitude muito baixa; estimar condutância inicial, ruído e deriva.

**Variáveis mantidas constantes:** volume; geometria; área exposta dos eletrodos; tempo desde a montagem; temperatura inicial; taxa de amostragem; cabos; fixação mecânica; iluminação da câmera.

**Critério de aprovação:** não haver vazamento; temperatura estável; corrente na faixa instrumental; linha de base estimável; ausência de deriva abrupta; imagem sem alterações espontâneas relevantes.

## 10. Fase 2 — determinação da janela de leitura

**Objetivo:** encontrar uma condição de medição que permita observar o estado da célula sem modificá-lo significativamente.

**Desenho:** a variável manipulada será a amplitude de leitura; permanecerão constantes duração da leitura, número de leituras, intervalo, temperatura, geometria e taxa de amostragem.

**Procedimento:** medir a condutância inicial; aplicar um bloco de leituras na menor amplitude tecnicamente mensurável; aguardar o intervalo previsto; medir novamente; aumentar a amplitude em um nível e repetir; randomizar a ordem dos níveis em células adicionais para excluir efeito acumulativo; executar um grupo sham no mesmo período; comparar a deriva da célula lida com a deriva espontânea do sham.

**Métrica:**

$$D_{\mathrm{read}} = \frac{|G_N - G_0|}{G_0}$$

onde $G_0$ é a condutância anterior ao bloco e $G_N$ é a condutância após $N$ leituras.

**Critério provisório:** candidata a leitura quando a deriva após 100 leituras for inferior a 5%; a mudança não exceder substancialmente a deriva sham; não houver aquecimento significativo; não houver alteração visual ou química; a relação sinal-ruído for suficiente. O limite de 5% poderá ser revisado após o piloto e será então **congelado** para o confirmatório.

## 11. Fase 3 — mapeamento da escrita

**Objetivo:** determinar se estímulos elétricos produzem mudança de condutância persistente e dependente da dose.

**Fatores:** amplitude; duração; polaridade; número de pulsos; intervalo entre pulsos.

**Estratégia — mapeamento progressivo (um fator por vez):**

| Experimento | Fator variado | Constantes |
|---|---|---|
| 3A | Amplitude | Duração, intervalo e número de pulsos |
| 3B | Duração | Amplitude aprovada na fase anterior |
| 3C | Número de pulsos (1, 2, 4, 8, 16) | Amplitude e duração |
| 3D | Intervalo (curto, intermediário, longo) | Dose controlada |
| 3E | Polaridade | Somente quando a caracterização permitir testar ambas com segurança |

**Controles indispensáveis:** célula sem pulso de escrita *(G5)*; célula com pulso sham *(G6)*; G1 com constante de tempo semelhante; G2 sem material ativo; condição com energia semelhante e forma de onda diferente *(G8)*; registro térmico durante todos os pulsos *(G11)*.

**Critério de evidência de escrita:** a mudança superar o ruído da linha de base; superar a deriva sham; permanecer após a retirada do estímulo; haver alguma relação reproduzível com amplitude, duração ou número de pulsos; a temperatura, isoladamente, não explicar a resposta; o efeito ser observado em células diferentes.

## 12. Fase 4 — teste de retenção

**Objetivo:** determinar por quanto tempo o estado permanece distinguível.

**Condições:** três estados — baixo, intermediário e alto. Os estados deverão ser definidos **por faixas de condutância**, e não somente pelo protocolo usado para produzi-los.

**Tempos de medição:** imediatamente após a escrita; 1 s; 10 s; 60 s; 10 min; 1 h; 24 h.

**Cuidados metodológicos:** as leituras não deverão ocorrer com frequência suficiente para modificar o estado. Caso a leitura seja parcialmente perturbativa, utilizar células diferentes para tempos tardios ou corrigir o desenho experimental.

**Análise — modelos concorrentes:** decaimento exponencial; bi-exponencial; lei de potência; modelo fracionário; modelo nulo de deriva linear.

**Critério de retenção:** um estado será considerado retido quando sua distribuição permanecer distinguível da linha de base, do grupo sham, do estado baixo e da variabilidade entre ciclos.

## 13. Fase 5 — consolidação por repetição

**Objetivo:** testar se uma exposição repetida produz memória mais persistente.

**Condições:** estados criados com 1, 4 e 16 pulsos, com duas comparações sempre que possível:

- **Comparação A (número de pulsos):** mesma amplitude e duração por pulso.
- **Comparação B (energia total):** diferentes formas de estímulo com energia ou carga total aproximadamente equivalente.

**Hipótese:** $\tau_{16} > \tau_{4} > \tau_{1}$, onde $\tau$ representa uma medida de retenção *(definição operacional de τ: ver nota de revisão N-02)*.

**Controle térmico:** registrar a temperatura em todas as condições. Se o grupo com 16 pulsos aquecer mais, incluir controle térmico sem escrita equivalente; intervalos mais longos entre pulsos; ou comparação com dose total equivalente distribuída de outra maneira.

**Critério de consolidação:** o aumento da retenção deverá permanecer presente depois de controlar energia, carga, temperatura, condutância inicial pós-escrita e lote da célula.

## 14. Fase 6 — determinação do reset

**Objetivo:** encontrar um procedimento capaz de restaurar a célula sem danificá-la.

**Ordem dos testes** (da alternativa menos interventiva à mais interventiva): repouso → descarga passiva → conexão controlada em condição neutra → pulso de polaridade oposta → sequência pulsada → sinal alternado dentro da janela previamente caracterizada.

**Métrica de recuperação:**

$$R_{\mathrm{reset}} = 1 - \frac{|G_{\mathrm{pós\text{-}reset}} - G_{\mathrm{inicial}}|}{|G_{\mathrm{pós\text{-}set}} - G_{\mathrm{inicial}}|}$$

Valores próximos de 1 indicam maior recuperação do estado inicial.

**Reset válido** se: aproximar a célula do estado inicial; não produzir aquecimento excessivo; não gerar alteração visual de dano; puder ser repetido; não reduzir progressivamente a janela ON/OFF; não causar aumento contínuo da corrente de fuga.

**Refutação:** o reset será rejeitado se a aparente recuperação resultar de ruptura da conexão; vazamento; perda do eletrólito; degradação dos eletrodos; ou dano irreversível.

## 15. Fase 7 — endurance

**Objetivo:** medir quantos ciclos de escrita e reset a célula suporta.

**Ciclo básico:** `Linha de base → SET → READ → repouso → READ → RESET → READ`

**Estratégia progressiva:** bloco inicial curto → inspeção → bloco intermediário → inspeção → bloco ampliado, somente se a célula permanecer estável. O número-alvo de ciclos será definido depois do piloto.

**Métricas:** $G_{on}$; $G_{off}$; janela ON/OFF; energia de escrita; energia de reset; tempo de chaveamento; taxa de falha; temperatura; deriva acumulada.

**Falha funcional** (condições pré-registradas): desaparecimento da separação ON/OFF; impossibilidade de reset; corrente fora da faixa; degradação acima do limite; variação excessiva entre ciclos; vazamento; alteração térmica ou visual crítica.

## 16. Fase 8 — renormalização offline

**Objetivo:** testar o equivalente operacional do "sono artificial".

**Definição:** o protocolo offline é uma intervenção aplicada após a formação dos estados, destinada a reduzir estados espúrios ou fracos sem eliminar estados reforçados.

**Grupos:** estado fraco sem protocolo offline *(G9)*; estado fraco com protocolo offline; estado forte sem protocolo offline *(G10)*; estado forte com protocolo offline; célula não treinada com protocolo offline.

**Procedimento:** produzir o estado fraco; produzir o estado forte em outra célula ou condição randomizada; confirmar os estados por leitura; aguardar o mesmo intervalo; aplicar o protocolo offline; medir imediatamente; medir novamente durante a retenção; comparar com os grupos sem protocolo offline.

**Métrica de seletividade:**

$$S = \frac{\Delta G_{\mathrm{fraca}}/G_{\mathrm{fraca}}}{\Delta G_{\mathrm{forte}}/G_{\mathrm{forte}}}$$

**Critério de sucesso:** $S > 1$; intervalo de confiança excluindo 1; o estado forte continuar funcional; a diferença não ser explicada exclusivamente por valores iniciais diferentes; o resultado se repetir em lotes independentes.

## 17. Regras de interrupção

O estímulo deverá ser interrompido imediatamente em caso de: temperatura acima do limite definido na avaliação de risco; bolhas inesperadas; vazamento; fumaça ou odor; mudança visual abrupta; saturação da medição; corrente mantida no limite do instrumento; perda do sensor térmico; falha de aquisição; ruptura da vedação; comportamento elétrico instável.

Cada ocorrência receberá um código e será mantida no banco de dados. **Resultados interrompidos não deverão ser simplesmente apagados.**

## 18. Plano de análise

### 18.1 Análise primária

Comparar $\Delta G_{\mathrm{ret}}(60\,\mathrm{s})$ entre: célula experimental; sham; RC; célula sem material ativo. **A unidade independente será a célula, não cada leitura individual.**

### 18.2 Estrutura hierárquica

Os dados possuem pelo menos três níveis: leituras dentro de ciclos; ciclos dentro de células; células dentro de lotes. A análise deverá considerar essa estrutura para evitar tratar milhares de leituras da mesma célula como milhares de réplicas independentes.

### 18.3 Comparação de modelos

Separar os dados por célula ou por lote: conjunto para ajuste; conjunto para validação; conjunto confirmatório externo. Comparar: resistor; RC; RC com deriva; modelo térmico; modelo memristivo de um estado; modelo de dois estados.

### 18.4 Relato

Apresentar: dados individuais; medianas ou médias conforme a distribuição; intervalos de confiança; tamanho de efeito; variabilidade por lote; falhas; exclusões; resultados negativos; resíduos dos modelos.

## 19. Certificados experimentais

| Certificado | Critério de aprovação |
|---|---|
| **C0 — proveniência** | Existirem: ID da célula; lote; composição; geometria; protocolo original; versão do software; dados brutos; fotografias; hash dos arquivos |
| **C1 — memória** | Modelo com estado superar resistor e RC em dados não usados no ajuste |
| **C2 — leitura** | Leitura dentro do limite de perturbação congelado |
| **C3 — retenção** | Estado permanecer distinguível durante o tempo-alvo |
| **C4 — endurance** | Célula completar o número-alvo de ciclos sem degradação superior ao limite |
| **C5 — reset** | Estado restaurável repetidamente sem dano dominante |
| **C6 — segurança operacional** | Condição experimental sem violação das regras de parada |

## 20. Critério final de decisão

**Avançar para a matriz 2 × 2** quando: C0, C1, C2, C3, C5 e C6 aprovados; a variabilidade permitir distinguir pelo menos dois estados; o efeito for repetido em três lotes.

**Reformular a célula** se: houver memória, mas a variabilidade for excessiva; a leitura alterar o estado; o reset apresentar baixa repetibilidade; a retenção for curta demais para a aplicação; a geometria dominar o comportamento; o efeito surgir somente em parte dos lotes.

**Rejeitar a configuração dispersa** se: o efeito aparecer apenas na interface contínua; houver sedimentação dominante; a coalescência for irreversível; o reset depender de dano físico; a dispersão eliminar a repetibilidade. *A rejeição do G4 não encerra o projeto: a arquitetura poderá continuar baseada em módulos interfaciais confinados.*

## 21. Sequência executiva resumida

```
 1. Calibrar instrumentos com resistor e RC
 2. Montar e qualificar a célula
 3. Medir linha de base
 4. Determinar leitura pouco perturbativa
 5. Mapear escrita por amplitude e duração
 6. Testar número e intervalo dos pulsos
 7. Medir retenção
 8. Testar consolidação
 9. Determinar reset
10. Avaliar endurance
11. Testar renormalização offline
12. Replicar em três lotes
13. Emitir certificados
14. Decidir avanço para matriz 2 × 2
```

---

## 22. Mapa de integração com os documentos do projeto

> *Seção acrescentada na organização do repositório (não faz parte do texto original do plano).*

| Fase ANF1-EXP-01 | Etapa correspondente no protocolo (§7) | Grupos usados | Marco do desenvolvimento | Certificados gerados |
|---|---|---|---|---|
| Fase 0 — instrumentos | Etapa A — qualificação | G0, G1, sham | M1 | — |
| Fase 1 — qualificação da célula | Etapa B — linha de base | G3 (montagem) | M1 | C0, C6 |
| Fase 2 — janela de leitura | Etapa C — janela de leitura | G3 + sham (G6) | M1 | C2 |
| Fase 3 — mapeamento da escrita | Etapa D — mapeamento de escrita | G1, G2, G3, G5, G6, G8, G11 | M2 | C1 (parcial) |
| Fase 4 — retenção | Etapa E — retenção | G3, sham | M3 | C3 |
| Fase 5 — consolidação | Etapa H (dose–retenção) | G3, G8, G11 | M4 | — (H2) |
| Fase 6 — reset | Etapa F — reset | G3 | M3 | C5 |
| Fase 7 — endurance | Etapa G — endurance | G3 | M3 | C4 |
| Fase 8 — renormalização offline | Etapa H (protocolo offline) | G9, G10 | M4 | — (H5) |
| Decisão final | §11 do protocolo | Todos | M5 (portão) | — |

**Diferenças deliberadas em relação ao protocolo v1.0:** o plano separa a antiga Etapa H em duas fases (consolidação = Fase 5; renormalização offline = Fase 8), o que é mais claro; e detalha a ordem de intervenção do reset em seis passos (o protocolo tinha quatro). Ambas as mudanças são compatíveis e devem ser incorporadas ao DOCX na v1.1 (P-06).

## 23. Notas de revisão (achados da análise de 10/10/2026)

> *Seção acrescentada pela revisão. Não altera o texto do plano; lista pendências a resolver antes do estudo confirmatório.*

| ID | Achado | Prioridade | Ação recomendada |
|---|---|---|---|
| N-01 | Vocabulário duplo de controles: o plano usa nomes descritivos ("sham", "sem pulso de escrita") enquanto o protocolo define códigos G5–G12 | P1 | Adotar os códigos G em toda futura revisão do plano (o §22 faz o mapeamento provisório) |
| N-02 | τ (Fase 5, hipótese τ₁₆ > τ₄ > τ₁) **não está definido operacionalmente** — pode ser constante de tempo, tempo até cair abaixo do limiar ou área sob a curva de retenção | P1 | Definir no piloto (sugestão: tempo para ΔG_ret cair a 50% do valor inicial, por interpolação) e **congelar antes do confirmatório** |
| N-03 | Condições de armazenamento para a medição de 24 h não especificadas (temperatura, vedação, evaporação, posição, célula energizada ou flutuante) | P1 | Acrescentar "condições de retenção de longo prazo" como variável controlada; fotografar ao final |
| N-04 | O plano define *o que comparar* (ΔG_ret entre grupos) mas não *como testar* — falta modelo estatístico e contraste primário | P1 | Modelo misto (efeitos fixos: grupo; aleatórios: lote e célula) + teste de permutação no nível da célula; contraste primário G3 vs G1; demais contrastes secundários (controle de multiplicidade) |
| N-05 | Mapeamento progressivo 3A→3E pode confundir efeito de fator com tempo-de-sistema se executado sempre na mesma ordem na mesma célula | P2 | Randomizar a ordem entre células ou usar células independentes por sub-experimento (já permitido pelo protocolo v1.0, Etapa D) |
| N-06 | $R_{\mathrm{reset}}$ é indefinido ou explosivo quando a escrita falha ($\lvert G_{\mathrm{pós\text{-}set}} - G_{\mathrm{inicial}}\rvert \approx 0$) | P2 | Computar somente quando a escrita atingir margem pré-definida; caso contrário registrar "escrita inválida". Reportar sempre os valores brutos de ΔG ao lado de R |
| N-07 | A lista de interrupção tem ~11 eventos, mas o protocolo define apenas códigos S1–S6 | P2 | Estender a tabela de códigos (S7–S11) em vez de códigos ad hoc; manter a regra de retenção dos dados interrompidos |
| N-08 | Fases 3 e 4 geram múltiplas comparações exploratórias | P3 | Rotular explicitamente as saídas das Fases 3–4 como exploratórias; carregar **uma única condição escolhida** para o confirmatório |

**Veredito da revisão:** o plano está **consistente com o protocolo v1.0** em todos os pontos verificáveis — variável primária ΔG_ret(60 s), ordem de intervenção do reset, critérios C0–C6, portão de avanço para 2×2 e exceção da configuração dispersa. As oito notas são resolvíveis sem redesenho. Os pontos mais fortes do plano, que devem ser preservados em qualquer revisão: **H0 exaustiva (incluindo dano como explicação), unidade independente = célula (anti-pseudorreplicação), randomização com cegamento por código, parâmetros congelados após o piloto e árvore de decisão final com falha limitada** (rejeitar G4 não mata o projeto).

---

*Histórico:*
- *v1.0 (10/10/2026) — transcrição do plano ANF1-EXP-01 com normalização de fórmulas e formatação.*
- *v1.1-rascunho (10/10/2026) — seções 22 (mapa de integração) e 23 (notas de revisão N-01…N-08) acrescentadas pela organização do repositório.*
