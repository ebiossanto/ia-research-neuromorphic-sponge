# 07 — Plano de Análise Estatística ANF1-EXP-01

| Campo | Valor |
|---|---|
| **Código** | ANF1-STAT-02 |
| **Versão** | 1.0 (transcrição de trabalho) |
| **Objeto** | Transforma os critérios estatísticos (doc 06) em um procedimento fechado de análise, da validação dos dados à emissão dos certificados |
| **Piloto recomendado** | **N = 45 células** no núcleo experimental (3 lotes × 5 condições × 3 células) + 5 execuções G0 + 5 G1 + 5 sham instrumental |

> O tamanho do piloto **não** pretende provar definitivamente a hipótese; permite estimar variabilidade entre células e lotes, observar falhas e planejar corretamente o confirmatório.

---

## 1. Objetivos da análise

A análise deverá responder, nesta ordem:

1. O sistema de medição é confiável?
2. A célula completa apresenta alteração elétrica superior aos controles?
3. A alteração persiste após o estímulo?
4. A resposta depende da dose ou do histórico?
5. A leitura modifica o estado?
6. O estado pode ser apagado de forma controlada?
7. O efeito é reproduzível entre células e lotes?
8. A resposta permanece após controlar temperatura, energia e deriva?
9. Os dados são mais bem explicados por um modelo com memória do que por resistor, RC ou deriva térmica?
10. Há evidência suficiente para avançar ao estudo confirmatório?

> O valor de $p$ será tratado como uma medida da incompatibilidade entre os dados e o modelo nulo, **não** como probabilidade de a hipótese ser verdadeira. A decisão combinará tamanho de efeito, intervalo de confiança, relevância prática e replicação.

## 2. Estrutura do piloto

### 2.1 Tamanho amostral recomendado

**Núcleo experimental:**

| Grupo | Condição | Células por lote | Lotes | Total |
|---|---|---|---|---|
| G2 | Eletrólito e eletrodos sem metal líquido ativo | 3 | 3 | 9 |
| G3-S | Célula completa, sham sem escrita | 3 | 3 | 9 |
| G3-P1 | Célula completa, 1 pulso | 3 | 3 | 9 |
| G3-P4 | Célula completa, 4 pulsos | 3 | 3 | 9 |
| G3-P16 | Célula completa, 16 pulsos | 3 | 3 | 9 |
| **Total** | | **15** | **3** | **45 células** |

**Controles eletrônicos** (não contados como células): G0 resistor comercial — 5 execuções completas; G1 circuito RC — 5 execuções completas; sham instrumental sem amostra — 5 execuções completas.

### 2.2 Justificativa

O piloto precisa revelar quatro fontes de variação: erro instrumental; variação entre ciclos da mesma célula; variação entre células; variação entre lotes. Com três lotes e três células por condição em cada lote, será possível observar se o efeito aparece de forma consistente ou se depende de um único lote. **Entretanto, nove células por condição ainda constituem uma amostra piloto, inadequada para uma afirmação confirmatória definitiva.**

As diretrizes de reprodutibilidade distinguem repetições técnicas de réplicas experimentais independentes e recomendam que a natureza de $n$ seja declarada explicitamente. Leituras repetidas da mesma célula não aumentarão o número de réplicas independentes.

### 2.3 Extensão opcional G4

A célula com hidrogel ou partículas dispersas **não** deverá entrar imediatamente no núcleo do piloto. Se G3 apresentar memória reproduzível, adicionar: 3 lotes × 4 células G4 = **12 células G4**, totalizando $N_{\mathrm{piloto\ ampliado}} = 45 + 12 = 57$.

A extensão G4 testa a formulação específica da "esponja", enquanto o núcleo de 45 células valida primeiro o mecanismo interfacial.

## 3. Natureza do tamanho amostral

O tamanho do piloto **não** foi selecionado para detectar um valor arbitrário de $p < 0{,}05$. Ele foi dimensionado para: verificar viabilidade; obter estimativas preliminares de variância; identificar efeitos de lote; estimar correlação entre medidas da mesma célula; estimar taxa de falha; testar a rotina de análise; selecionar a faixa de estímulo; calcular o estudo confirmatório.

O tamanho confirmatório será calculado posteriormente **por simulação de modelo misto** — fórmulas simples de poder são inadequadas para estruturas com efeitos aleatórios; a simulação incorpora lote, célula, medidas repetidas, perdas e interação com o tempo.

## 4. Aleatorização

Dentro de cada lote, as 15 células serão alocadas aleatoriamente (3 para cada condição). **A ordem de medição também será randomizada dentro do lote.** Não deverão ser medidas primeiro todas as células sham e depois todas as estimuladas — isso confundiria o tratamento com horário; envelhecimento da preparação; temperatura ambiental; deriva do instrumento; experiência do operador. A sequência aleatória será criada antes do início e arquivada com o protocolo.

## 5. Mascaramento

Sempre que possível: células com códigos sem indicação visível do grupo; arquivos analisados com `device_id` mas sem o nome do tratamento; correspondência código↔grupo em arquivo separado; gráficos e modelos primários gerados **antes** da abertura dos códigos. O operador poderá conhecer a sequência elétrica aplicada, mas a análise deverá ser tão cega quanto tecnicamente possível.

## 6. Conjuntos de análise

| Conjunto | Inclui | Uso |
|---|---|---|
| **6.1 Técnico completo** | Todas as 45 células montadas | Rendimento de fabricação; células inicialmente funcionais; vazamento; falha de vedação; interrupções de segurança; circuitos abertos; curtos; falhas de leitura, de SET e de RESET |
| **6.2 Experimental principal** | Células corretamente randomizadas, com protocolo atribuído, linha de base válida e ao menos uma medição pós-intervenção válida | **Uma célula que não responder à escrita permanece na análise: "não responder" constitui resultado experimental, não motivo de exclusão** |
| **6.3 Por protocolo** | Células que completaram integralmente linha de base, intervenção, leitura, retenção até 60 s e monitoramento térmico | Análise secundária de sensibilidade |

## 7. Desfechos

### 7.1 Desfecho primário

A **mudança logarítmica de condutância após 60 segundos**:

$$Y_{60} = \ln\left(\frac{G_{60\,\mathrm{s}}}{G_{\mathrm{base}}}\right)$$

A escala logarítmica é preferível porque: condutância é positiva; razões são mais interpretáveis que diferenças absolutas; a variância pode crescer com a média; aumentos e reduções tornam-se mais simétricos. Para apresentação, o resultado será reconvertido em variação percentual:

$$\%\Delta G_{60} = 100\left(e^{Y_{60}} - 1\right)$$

### 7.2 Desfechos secundários

Condutância imediatamente após a intervenção; em 1 s, 10 s, 60 s, 10 min, 1 h e 24 h; razão $G_{\mathrm{ON}}/G_{\mathrm{OFF}}$; área do laço corrente-tensão; energia por transição; carga transferida; pico de temperatura; tempo para atingir o estado; deriva decorrente da leitura; recuperação após reset; taxa de falha; ocorrência de bolhas; número de ciclos até falha.

### 7.3 Desfechos exploratórios

Parâmetros do modelo memristivo; resposta fracionária; associação energia ↔ retenção; associação temperatura ↔ mudança elétrica; alterações de pH; características visuais da interface; diferenças entre G3 e o futuro G4. **Identificados como exploratórios; não poderão, isoladamente, emitir certificado.**

## 8. Verificação e limpeza dos dados

**8.1 Validação automática** antes da análise: unicidade de `device_id`; sequência temporal crescente; ausência de *timestamps* duplicados indevidos; correspondência comando ↔ tensão medida; saturação do ADC; valores impossíveis; lacunas de aquisição; sensor térmico ativo; hashes dos arquivos; versão do protocolo.

**8.2 Valores impossíveis** serão **marcados, mas não silenciosamente apagados**: tensão incompatível com o comando; corrente além da faixa; temperatura fora da faixa do sensor; condutância calculada com $V$ próximo de zero; energia negativa por convenção de sinal; *timestamps* retrocedendo.

**8.3 Regra para $V \approx 0$:** não calcular diretamente $G = I/V$ dentro da zona de incerteza instrumental próxima de zero. A condutância de leitura será estimada por média em janela estável, ou inclinação local de $I$ em função de $V$ quando houver várias pequenas tensões.

## 9. Exclusões

Nenhuma célula será excluída simplesmente por apresentar resposta extrema. Exclusões técnicas permitidas: vazamento anterior à intervenção; circuito aberto antes da linha de base; curto-circuito de montagem; falha comprovada de aquisição; comando não aplicado; saturação durante todo o período relevante; perda do sensor térmico quando a temperatura for necessária; troca comprovada de identificação; corrupção do arquivo bruto; desvio documentado do protocolo.

**Todas as células excluídas da análise física permanecerão no relatório técnico de falhas.**

## 10. Análise descritiva

Para cada condição **e lote**: todos os pontos individuais; mediana; média quando apropriada; desvio-padrão; intervalo interquartil; mínimo e máximo; IC 95%; número exato de células; falhas; exclusões.

> Com apenas três células por condição dentro de cada lote, **os pontos individuais serão mais informativos que barras isoladas de média e erro.**

**Gráficos obrigatórios:** condutância individual antes e depois; linhas conectando medidas da mesma célula; retenção ao longo do tempo; resposta por lote; temperatura durante os pulsos; energia versus alteração de condutância; distribuição das falhas; curva corrente-tensão; resíduos dos modelos.

## 11. Contrastes estatísticos

### 11.1 Contraste primário

$$C_1 = \mu_{\mathrm{G3\text{-}P4}} - \mu_{\mathrm{G3\text{-}S}}$$

O grupo de quatro pulsos será a condição primária **provisória** por representar dose intermediária. Essa escolha deverá ser confirmada antes da coleta ou alterada com justificativa prévia. O contraste responde: *quatro pulsos produzem mudança retida maior que a deriva observada na célula sham?*

### 11.2 Contrastes secundários pré-especificados

$$C_2 = \mu_{\mathrm{G3\text{-}P1}} - \mu_{\mathrm{G3\text{-}S}} \quad C_3 = \mu_{\mathrm{G3\text{-}P16}} - \mu_{\mathrm{G3\text{-}S}} \quad C_4 = \mu_{\mathrm{G3\text{-}P4}} - \mu_{\mathrm{G2}} \quad C_5 = \mu_{\mathrm{G3\text{-}P16}} - \mu_{\mathrm{G3\text{-}P1}}$$

### 11.3 Tendência de dose

Tendência ordenada $P1 < P4 < P16$ usando o logaritmo do número de pulsos como preditor: $d = \log_2(N_{\mathrm{pulsos}})$ (valores 0, 2 e 4). **Para o sham, a dose será tratada separadamente, não como $\log_2(0)$.**

## 12. Modelo estatístico primário

$$Y_{ij} = \beta_0 + \beta_1 \mathrm{Tratamento}_{ij} + u_j + \varepsilon_{ij}$$

com $u_j \sim N(0, \sigma^2_{\mathrm{lote}})$ e $\varepsilon_{ij} \sim N(0, \sigma^2)$. No piloto, com apenas três lotes, a variância de lote terá grande incerteza. Por isso, **análise de sensibilidade** tratando lote como: efeito aleatório; efeito fixo; fator de estratificação descritiva. A conclusão piloto deverá ser consistente nas três apresentações ou a incerteza deverá ser explicitamente relatada.

## 13. Modelo longitudinal de retenção

$$Y_{ijkt} = \beta_0 + \beta_1 \mathrm{Tratamento}_i + \beta_2 \mathrm{Tempo}_t + \beta_3 (\mathrm{Tratamento} \times \mathrm{Tempo})_{it} + u_{\mathrm{lote},j} + u_{\mathrm{célula},k(j)} + \varepsilon_{ijkt}$$

O tempo será inicialmente tratado como **categórico** — não devemos presumir decaimento exponencial antes de observar os dados. Posteriormente comparados: exponencial; bi-exponencial; lei de potência; fracionário; deriva linear; sem retenção. Seleção pela capacidade de **prever células ou lotes não usados no ajuste**, não apenas pelo ajuste aos dados originais.

## 14. Ajuste por temperatura

$$Y_{60} = \beta_0 + \beta_1 \mathrm{Tratamento} + \beta_2 \Delta T_{\max} + u_{\mathrm{lote}} + \varepsilon$$

Comparar: modelo sem temperatura; modelo ajustado; modelo com interação tratamento × temperatura.

**Interpretação:** se o efeito do tratamento permanecer, a hipótese de memória ganha sustentação; se desaparecer completamente, o resultado será classificado como **potencialmente térmico**; se tratamento e temperatura forem fortemente colineares, o piloto deverá ser reformulado para incluir controle térmico independente.

## 15. Multiplicidade

Contraste primário com $\alpha = 0{,}05$. Os **quatro contrastes secundários + tendência de dose** (família de 5) corrigidos por **Holm**. Resultados exploratórios com controle de taxa de falsas descobertas de **Benjamini-Hochberg**, $q = 0{,}05$. Não serão selecionadas apenas comparações favoráveis após a inspeção dos resultados.

## 16. Critério de evidência no piloto

O piloto **não** terá decisão binária baseada exclusivamente em $p$.

**Sinal favorável forte** — quando: a estimativa de $C_1$ estiver na direção prevista; o IC 95% excluir zero; a estimativa exceder a diferença mínima relevante de 20%; todos os lotes com efeito na mesma direção; G3 superar G2 e sham; associação persistente após ajuste térmico; tendência de dose coerente; sem violação de segurança relevante.

**Sinal favorável, mas inconclusivo** — quando o efeito estimado for relevante e a direção consistente, mas o IC incluir zero ou a margem de 20%. **Esse resultado justifica o confirmatório, mas não emite certificado definitivo.**

**Resultado negativo informativo** — quando o IC for suficientemente estreito para excluir o efeito mínimo relevante; ou a resposta for equivalente a sham, G2 ou RC; ou for explicada por temperatura.

**Resultado inconclusivo por imprecisão** — quando o IC incluir zero, efeitos negativos e efeitos positivos relevantes. **O problema é falta de precisão, não evidência de ausência.**

## 17. Critério de viabilidade do piloto

O piloto será operacionalmente viável se: ≥ 80% das células montadas produzirem linha de base válida; ≥ 80% completarem a medição de 60 s; violação de segurança < 10%; leitura com relação sinal-ruído suficiente; temperatura disponível em ≥ 95% dos ensaios; dados brutos e metadados íntegros; pelo menos dois estados operacionalmente distinguíveis.

> **São critérios de engenharia piloto, não limites universais.**

## 18. Estimativa da variância para o confirmatório

O piloto fornecerá $\hat{\sigma}^2_{\mathrm{lote}}$, $\hat{\sigma}^2_{\mathrm{célula}}$, $\hat{\sigma}^2_{\mathrm{resíduo}}$ e a correlação intraclasse:

$$ICC = \frac{\sigma^2_{\mathrm{lote}}}{\sigma^2_{\mathrm{lote}} + \sigma^2_{\mathrm{célula}} + \sigma^2_{\mathrm{resíduo}}}$$

Como estimativas de pilotos pequenos podem ser instáveis, o confirmatório **não** deverá usar apenas o desvio-padrão pontual observado. Para planejar conservadoramente: limite superior do IC da variância; ou inflação de 15–25% do desvio-padrão; acrescida da taxa de perda técnica observada.

## 19. Cálculo do confirmatório após o piloto

Dimensionado **por simulação**. Parâmetros de entrada: $\delta_G = 0{,}20$; $\alpha = 0{,}05$; poder $1-\beta = 0{,}90$; três ou mais lotes; variância entre lotes; variância entre células; número de medidas repetidas; correlação temporal; taxa de falha; ajuste de multiplicidade.

**Regra de escolha:** selecionar o menor desenho no qual pelo menos 90% das simulações: recuperem o efeito na direção correta; produzam IC 95% excluindo zero; tenham limite inferior compatível com a margem prática; mantenham convergência adequada; apresentem resultados estáveis diante das perdas previstas.

## 20. Estimativa provisória do confirmatório

Antes dos dados do piloto, não é possível definir tamanho exato sem inventar a variância. Para planejamento de materiais, uma faixa racional:

- **mínimo:** 24 células por condição;
- **provável:** 30 a 40 células por condição;
- distribuídas em **pelo menos 4 lotes**, com 6 a 10 células por condição em cada lote.

> Faixa apenas logística. O valor final será produzido pela simulação alimentada pelos dados reais do piloto.

## 21. Dados ausentes e falhas

- **Falha instrumental** sem nenhuma medição válida: excluir da análise física; manter no relatório técnico; substituir a célula somente conforme regra pré-definida.
- **Falha da célula** (não responder; perder o estado; não aceitar reset; circuito aberto; degradação; critério de parada): o evento será mantido **como resultado**.
- **Ausência em 24 horas** com dados válidos até 1 hora: manter as observações anteriores; não imputar automaticamente o valor de 24 h; registrar o motivo; análise longitudinal compatível com dados incompletos quando justificável.

## 22. Análises de sensibilidade

A conclusão será testada por: modelo com lote aleatório; modelo com lote fixo; análise robusta; bootstrap estratificado por lote; dados completos; conjunto por protocolo; inclusão/exclusão de falhas técnicas justificadas; condutância relativa; log-razão; ajuste e não ajuste pela temperatura. **Se a conclusão mudar substancialmente, o resultado será classificado como instável.**

## 23. Relatório obrigatório do piloto

**Fluxo das amostras:** células planejadas → montadas → qualificadas → randomizadas → estimuladas → com leitura válida → com retenção válida → incluídas na análise.

**Resultados:** total exato por grupo; dados por lote; efeito estimado; IC 95%; valor de $p$; efeito ajustado por temperatura; taxa de falha; eventos de segurança; parâmetros de variância; recomendação para o confirmatório.

**Conclusão padronizada (uma de quatro):** avançar sem alteração importante; avançar com ajuste de protocolo; repetir piloto por imprecisão ou falha técnica; interromper ou substituir a configuração da célula.

## 24. Decisão sobre o tamanho do piloto

**Plano recomendado: N = 45 células** — $3\ \text{lotes} \times 5\ \text{condições} \times 3\ \text{células} = 45$, mais 5 execuções G0, 5 G1 e 5 sham instrumentais.

**Versão mínima**, caso haja restrição material: $3\ \text{lotes} \times 3\ \text{condições} \times 3\ \text{células} = 27$, com condições G2; G3-sham; G3 com quatro pulsos. Essa versão testa a existência inicial do fenômeno, **mas não permite estimar adequadamente a relação dose-resposta** entre 1, 4 e 16 pulsos. O plano de 45 células é metodologicamente preferível.

### Síntese decisória

| Elemento | Definição |
|---|---|
| Unidade experimental | Uma célula fabricada e testada independentemente |
| Piloto principal | **45 células** |
| Lotes | 3 |
| Células por condição | 9 (3 por lote) |
| Condições | G2, sham, 1 pulso, 4 pulsos, 16 pulsos |
| Desfecho primário | Log-razão de condutância em 60 segundos |
| Contraste primário | G3 com 4 pulsos versus G3-sham |
| Alfa | 0,05 bilateral |
| Multiplicidade | Holm para hipóteses secundárias |
| Margem prática inicial | 20% de mudança retida |
| Análise | Modelo misto por lote |
| Confirmação | **Não será baseada apenas no piloto** |
| Poder do confirmatório | 90%, calculado por simulação |
| Evolução para G4 | Apenas após sinal funcional em G3 |

> **A principal decisão é separar claramente piloto de confirmação.** As 45 células são suficientes para revelar viabilidade, dose-resposta grosseira, variabilidade e efeito de lote; o certificado definitivo de memória deverá depender do estudo confirmatório calculado com os parâmetros reais obtidos nesse piloto.

---

## 25. Mapa de integração e efeitos sobre os documentos anteriores

> *Seção acrescentada na organização do repositório.*

| Item deste plano | Efeito | Documento afetado |
|---|---|---|
| Desfecho primário = log-razão $Y_{60}$ (decidido, não mais "a definir") | **Resolve** item da lista de congelamento (doc 06 §21) | Doc 06 §3 |
| Contraste primário = G3-P4 vs G3-S (refinamento de "escrita vs sham") | Refina e especifica | Doc 06 §5.1, §12 |
| Piloto = 45 células | **Supera** as descrições anteriores de piloto (doc 05 §5 "3 células/condição"; doc 06 §13.1) | Docs 05 e 06 na v1.1 do DOCX (P-06) |
| Faixa provisória do confirmatório = 24–40 células/condição | **Supera** o "mínimo 15 células" do DOCX v1.0 §8.4 | DOCX v1.1 (P-06) |
| Condições G3-S/P1/P4/P16 | Subcondições do G3; coerente com a sequência de fases | Doc 05 §11 (Fase 3C) |
| Simulação de poder com entradas definidas | Alimenta | DEV-12 / doc 06 §13.2 |
| TOST de leitura não aparece no piloto | Ver N-20 | Doc 06 §6 |

## 26. Notas de revisão (achados da análise de 10/10/2026)

> *Seção acrescentada pela revisão. Não altera o texto do plano.*

**Forças:** separação piloto × confirmatório explícita e defensável; escala de evidência em **quatro categorias** que distingue "inconclusivo por imprecisão" de "negativo informativo" (ausência de evidência ≠ evidência de ausência); três camadas de controle (instrumental/sham, eletrônico G0/G1, celular G3-S/G2); randomização da *ordem de medição* (não só da alocação) — evita confundir tratamento com deriva temporal; tempo como categórico antes de assumir exponencial; regra de conservadorismo na variância (IC superior ou inflação 15–25%).

| ID | Achado | Prioridade | Ação recomendada |
|---|---|---|---|
| N-16 | **Ambiguidade de escala de δ:** o modelo usa log-razão, mas δ_G = 0,20 foi definido em unidades de ΔG (doc 06 §4.1). "20%" tem três leituras diferentes: ΔG = 0,20; $e^{0{,}20}-1 = 0{,}221$; $\ln(1{,}20) = 0{,}182$. A regra "a estimativa exceder a diferença mínima relevante de 20%" (§16) está indeterminada | P1 | Congelar **uma** tradução: testar no modelo com $\delta_Y = \ln(1{,}20) \approx 0{,}182$ e reportar em %ΔG; escrever a regra de conversão na lista de congelamento |
| N-17 | **Poder do piloto como detector do "sinal forte":** com n = 9 por grupo, o contraste C1 requer $d \approx 1{,}53$ para poder 0,90 — ou SD entre células ≲ **0,13** se δ = 0,20. Se a variância real for maior, a categoria "inconclusivo por imprecisão" dominará | P2 | Declarar no relatório que imprecisão do piloto é **esperada e não é falha do projeto**; a via normal para o confirmatório é a categoria "sinal favorável inconclusivo" (§16), não "repetir piloto" (§23) — harmonizar as duas seções |
| N-18 | **Três versões de piloto em circulação:** "3 células/condição" (docs 05 e 06), "15 células mínimo" (DOCX §8.4) e "45 células" (este plano). O plano é o mais rigoroso, mas o DOCX v1.0 contradiz | P2 | Incorporar a estrutura de 45 células ao DOCX na v1.1 (P-06) e marcar as versões antigas como superadas neste doc (§25) |
| N-19 | **Contraste primário provisório** (G3-P4) está bem justificado (dose intermediária), mas a escolha entre P1/P4/P16 como primário deve ser tomada sem inspeção de resultados — o plano exige "confirmada antes da coleta ou alterada com justificativa prévia" | P2 | Adicionar à lista de congelamento (doc 06 §21): "condição primária = P4, salvo decisão documentada antes do primeiro dado" |
| N-20 | O **TOST de leitura** (doc 06 §6) não tem lugar definido no piloto; sem estimativa de deriva com sinal no piloto, δ_read = 5% é um chute | P3 | Incluir nos desfechos secundários do piloto a deriva com sinal após 100 leituras com IC, para calibrar a margem do TOST |
| N-21 | **Sham instrumental × G3-S:** há dois shams (sem amostra e celular). O plano os usa bem, mas o doc 06 não os nomeia como níveis separados de controle | P3 | Nomear na v1.1: sham instrumental (ruído do sistema), sham celular G3-S (deriva espontânea da célula) — a distinção protege a interpretação de C1 |

**Veredito da revisão:** o plano fecha o circuito documental do projeto — da validação de dados à emissão de certificados — e é o primeiro documento que **toma decisões** (log-razão, 45 células, contraste em P4) em vez de apenas listá-las como pendências. As duas correções P1/P2 (escala de δ; expectativa de imprecisão) são de redação e congelamento, não de desenho. A estrutura de 45 células é um salto qualitativo frente às 3 células/condição dos documentos anteriores e **deve prevalecer** sobre as versões antigas.

---

*Histórico:*
- *v1.0 (10/10/2026) — transcrição do plano de análise ANF1-STAT-02 com normalização de fórmulas; verificação numérica das estruturas amostrais (45/57/27) e do poder aproximado do contraste C1.*
- *v1.0+r (10/10/2026) — seções 25 (mapa de integração) e 26 (notas N-16…N-21) acrescentadas pela organização do repositório.*
