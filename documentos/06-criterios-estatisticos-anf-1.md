# 06 — Critérios Estatísticos do Projeto ANF-1

| Campo | Valor |
|---|---|
| **Código** | ANF1-STAT-01 |
| **Versão** | 1.0 (transcrição de trabalho) |
| **Escopo** | Define como o projeto decide que um efeito existe, é grande o suficiente e é reproduzível |
| **Relação** | Concretiza a pendência P-08 do documento de continuidade; especifica o DEV-06 do documento de desenvolvimento |

> **Princípio:** os critérios cumprem duas funções distintas — **detectar** um efeito e **demonstrar** que esse efeito é grande e reproduzível o suficiente para justificar a evolução do protótipo. A decisão não dependerá apenas de $p < 0{,}05$, mas da combinação entre tamanho de efeito, intervalo de confiança, limite de relevância prática, controles e replicação em lotes independentes. A American Statistical Association recomenda que valores de $p$ não sejam interpretados isoladamente nem como probabilidade de a hipótese ser verdadeira.

---

## 1. Princípios gerais

### 1.1 Unidade experimental

A unidade experimental primária será **uma célula neuromórfica fabricada, preparada e submetida independentemente ao protocolo**. Consequentemente:

- várias leituras da mesma célula são medidas repetidas;
- vários pulsos na mesma célula são observações internas;
- vários ciclos da mesma célula não constituem novas réplicas independentes;
- células diferentes produzidas no mesmo lote são réplicas experimentais **dentro** do lote;
- lotes produzidos em momentos diferentes são réplicas **independentes** de fabricação.

As leituras técnicas servem para estimar o erro de medição, mas não devem aumentar artificialmente o tamanho amostral. Diretrizes de reprodutibilidade distinguem réplicas técnicas de réplicas experimentais independentes e recomendam declarar claramente o significado de $n$.

### 1.2 Testes bilaterais e parâmetros gerais

Os testes confirmatórios serão bilaterais, exceto nos casos de equivalência ou não inferioridade com direção definida previamente.

$$\alpha = 0{,}05 \qquad \text{poder desejado} = 0{,}90 \qquad \beta = 0{,}10$$

Serão apresentados sempre: estimativa pontual; tamanho de efeito; intervalo de confiança de 95%; valor de $p$ exato; número de células; número de lotes; dados individuais; perdas e exclusões.

## 2. Populações de análise

| Conjunto | Inclui | Uso |
|---|---|---|
| **2.1 Técnico** | Todas as células montadas, inclusive as interrompidas por vazamento, saturação, aquecimento, falha de vedação/reset, instabilidade, circuito aberto ou curto | Rendimento de fabricação; taxa de falha; taxa de interrupção; segurança operacional |
| **2.2 Experimental válido** | Células que passaram pela qualificação inicial; têm linha de base válida; não sofreram falha instrumental; completaram a condição; atendem a critérios técnicos definidos antes da análise | Análises físicas |
| **2.3 Intenção experimental (principal)** | Células mantidas no grupo para o qual foram randomizadas, mesmo que não atinjam o estado esperado, desde que o protocolo tenha sido corretamente aplicado | Impede exclusão oportunista de células que "não responderam" |
| **2.4 Por protocolo (secundária)** | Apenas células que completaram integralmente o protocolo sem desvio técnico relevante | Análise secundária; conclusão confirmatória deve ser qualitativamente consistente nas duas |

## 3. Desfecho primário

$$Y = \Delta G_{\mathrm{ret}}(60\,\mathrm{s}) = \frac{G_{60\,\mathrm{s}} - G_{\mathrm{base}}}{G_{\mathrm{base}}}$$

Cada célula fornecerá **um único valor primário por condição planejada**. Caso a distribuição seja fortemente assimétrica, será utilizada a razão logarítmica:

$$Y_{\log} = \ln\left(\frac{G_{60\,\mathrm{s}}}{G_{\mathrm{base}}}\right)$$

A transformação utilizada deverá ser definida **antes** do estudo confirmatório.

## 4. Diferença mínima relevante (δ)

Uma diferença pode ser estatisticamente detectável, mas pequena demais para ter utilidade física. Valores **provisórios para o piloto**:

| Parâmetro | Valor provisório | Interpretação |
|---|---|---|
| **4.1 Memória retida** $\delta_G$ | $0{,}20$ | A célula experimental deverá apresentar mudança retida de condutância pelo menos 20 pontos percentuais maior que o controle |
| **4.2 Janela entre estados** | $G_{on}/G_{off} \geq 1{,}5$, i.e. $W = \log_{10}(G_{on}/G_{off}) \geq \log_{10}(1{,}5) \approx 0{,}176$ | Valor inicial; confirmatório usa limite congelado após o piloto |
| **4.3 Deriva de leitura** $\delta_{\mathrm{read}}$ | $5\%$ | Margem máxima tolerável |
| **4.4 Recuperação pelo reset** | $R_{\mathrm{reset}} \geq 0{,}80$ | Recuperação mínima de 80% da distância entre o estado escrito e o inicial |
| **4.5 Endurance** | Retenção ≥ 80% da janela inicial; taxa de falha de transição < 5%; nenhuma tendência acelerada de degradação no número-alvo de ciclos | — |

Todos serão revistos depois que o protótipo inicial estabelecer a escala real do dispositivo.

## 5. Critério estatístico para memória física

### 5.1 Comparação primária

A comparação primária será $G3_{\mathrm{escrita}} - G3_{\mathrm{sham}}$, avaliada por modelo misto:

$$Y_{ijk} = \beta_0 + \beta_1 \mathrm{Tratamento}_i + u_{\mathrm{lote},j} + u_{\mathrm{célula},k(j)} + \varepsilon_{ijk}$$

onde $\beta_1$ representa o efeito da escrita; $u_{\mathrm{lote}}$ a variação entre lotes; $u_{\mathrm{célula}}$ a variação entre células; $\varepsilon$ o erro residual. Para medidas ao longo do tempo, será incluído:

$$\beta_2 \mathrm{Tempo} + \beta_3 (\mathrm{Tratamento} \times \mathrm{Tempo})$$

Modelos mistos são adequados porque o experimento possui efeitos fixos (tratamento, tempo) e efeitos aleatórios (lote, célula). O cálculo de poder será feito **por simulação**, pois normalmente não existe solução analítica simples para toda a estrutura.

### 5.2 Critério de aprovação de H1 (todas as condições obrigatórias)

1. O IC de 95% do efeito excluir zero;
2. O valor de $p$, ajustado quando necessário, for inferior a 0,05;
3. **O limite inferior do IC de 95% exceder a diferença mínima relevante:** $\mathrm{IC}_{95\%,\mathrm{inferior}}(\beta_1) > \delta_G$;
4. O efeito superar o controle RC;
5. O efeito superar a célula sem material ativo (G2);
6. A direção do efeito for consistente nos três lotes;
7. Pelo menos dois dos três lotes apresentarem efeito individual na direção prevista;
8. Não houver interação fortemente contraditória entre lote e tratamento;
9. O efeito permanecer após ajuste pela temperatura;
10. A análise de sensibilidade não modificar a conclusão.

> Ultrapassar $\delta_G$ pelo limite inferior do IC é um critério **mais forte** do que simplesmente excluir zero.

## 6. Critério para leitura não destrutiva (TOST)

A leitura não destrutiva **não** deve ser avaliada por um teste convencional de "ausência de diferença": a falta de significância não demonstra equivalência. Será utilizado um teste de equivalência **TOST** com margem $\delta_{\mathrm{read}} = 0{,}05$:

$$-\delta_{\mathrm{read}} < \mu_{D_{\mathrm{read}}^{\mathrm{com\ sinal}}} < +\delta_{\mathrm{read}}$$

**Aprovação:** a leitura será considerada suficientemente não perturbativa se o IC de 90% estiver inteiramente contido em $[-0{,}05;\,+0{,}05]$ — o IC de 90% corresponde ao TOST com dois testes unilaterais a $\alpha = 0{,}05$.

Além disso: a deriva deverá ser compatível com o sham; não deverá existir tendência monotônica relevante ao longo das leituras; a temperatura não deverá explicar a deriva; pelo menos 90% das células deverão permanecer dentro da margem individual (critério exploratório de robustez).

> **Nota de revisão N-09:** a margem simétrica exige deriva **com sinal** $((G_N-G_0)/G_0)$; a métrica $D_{\mathrm{read}} = |G_N-G_0|/G_0$ é não-negativa e não pode ter IC contido em intervalo simétrico. Ver §20.

## 7. Critério para retenção

**7.1 Modelo longitudinal:** modelo misto com estado inicial, tempo, interação estado × tempo, lote e célula como efeitos aleatórios. Escala logarítmica da condutância se a variância aumentar com a média.

**7.2 Critério principal:** o estado será considerado retido no tempo $t$ quando:

$$\mathrm{IC}_{95\%,\mathrm{inferior}}\left[\mu_{\mathrm{ON},t} - \mu_{\mathrm{OFF},t}\right] > \delta_{\mathrm{estado}}$$

onde $\delta_{\mathrm{estado}}$ é a separação mínima funcional definida no piloto. Também será calculado o tempo até a janela cair abaixo do limite funcional.

**7.3 Comparação de modelos de decaimento:** exponencial; bi-exponencial; lei de potência; resposta fracionária; deriva linear; modelo nulo sem retenção. Seleção por erro de previsão em células não usadas no ajuste; AIC corrigido quando apropriado; análise de resíduos; estabilidade dos parâmetros; parcimônia.

> A hipótese de memória não será aceita apenas porque um modelo complexo ajusta melhor os mesmos dados nos quais foi treinado.

## 8. Critério para consolidação

Condições de 1, 4 e 16 pulsos; contraste primário = tendência ordenada $\tau_{16} > \tau_4 > \tau_1$. Análise com número de pulsos como variável ordinal; interação pulsos × tempo; temperatura como covariável; célula e lote como efeitos aleatórios.

**Aprovação:** tendência positiva ajustada com $p < 0{,}05$; IC do contraste 16 versus 1 excluindo zero; limite inferior ultrapassando a diferença mínima relevante; efeito persistindo após ajuste de temperatura e energia; mesma direção em todos os lotes; resultado mantido na comparação com carga ou energia total controlada.

> Se o efeito desaparecer ao ajustar pela temperatura, a interpretação será **"acumulação térmica"**, não consolidação.

## 9. Critério para reset

$$R_{\mathrm{reset}} = 1 - \frac{|G_{\mathrm{pós\text{-}reset}} - G_{\mathrm{inicial}}|}{|G_{\mathrm{pós\text{-}set}} - G_{\mathrm{inicial}}|}$$

**Critério individual:** reset bem-sucedido quando $R_{\mathrm{reset}} \geq 0{,}80$ e não houver violação de segurança.

**Critério do grupo:** limite inferior do IC de 95% da recuperação média ou mediana $> 0{,}80$; pelo menos 90% dos resets classificados como bem-sucedidos; limite superior do IC de 95% da taxa de falha abaixo de 10%; não haver tendência relevante de perda da janela ao longo dos ciclos; o reset superar repouso e descarga passiva, quando estes forem os controles.

> Para proporções, serão usados intervalos **binomiais exatos ou de Wilson**, evitando aproximações normais quando o número de falhas for pequeno.

## 10. Critério para endurance

**10.1 Desfechos:** número de ciclos até falha; probabilidade acumulada de sobrevivência; degradação da janela ON/OFF; mudança da energia de chaveamento; taxa de transições malsucedidas.

**10.2 Definição de falha:** janela abaixo do limite funcional; três falhas consecutivas de SET ou RESET; corrente fora da faixa operacional; violação térmica; vazamento; dano irreversível; perda da leitura válida.

**10.3 Análise:** curvas de sobrevivência por ciclo; mediana de ciclos até falha, se atingida; IC; modelo misto da degradação por ciclo; análise do coeficiente de inclinação.

**Aprovação provisória** no número-alvo $N$ de ciclos:

$$\mathrm{IC}_{95\%,\mathrm{inferior}}\left(\frac{W_N}{W_0}\right) > 0{,}80 \qquad \text{e} \qquad \mathrm{IC}_{95\%,\mathrm{superior}}(p_{\mathrm{falha}}) < 0{,}10$$

> **Nota de revisão N-10:** a unidade de $p_{\mathrm{falha}}$ precisa ser declarada (por transição ou por célula) — ver §20, com verificação numérica.

## 11. Critério para renormalização offline

Variável principal $S = \dfrac{\Delta G_{\mathrm{fraca}}/G_{\mathrm{fraca}}}{\Delta G_{\mathrm{forte}}/G_{\mathrm{forte}}}$. **Preferível analisar $\log S$**, porque razões positivas tendem a apresentar distribuição assimétrica.

**Aprovação:** $\mathrm{IC}_{95\%,\mathrm{inferior}}(\log S) > 0$ — o que equivale a $\mathrm{IC}_{95\%,\mathrm{inferior}}(S) > 1$. Além disso: a perda do estado forte não poderá exceder a margem funcional; o grupo sem protocolo offline deverá apresentar menor seletividade; a interação força × protocolo offline deverá ser estatisticamente sustentada; a direção deverá ser consistente em pelo menos três lotes; o resultado deverá permanecer após ajuste pelo valor inicial de condutância.

## 12. Multiplicidade

O projeto terá **um único contraste confirmatório primário**: G3 com escrita versus G3 sham para $\Delta G_{\mathrm{ret}}(60\,\mathrm{s})$, usando $\alpha = 0{,}05$.

- **Família de secundários pré-especificados → Holm** (controla o erro familiar; menos conservador que Bonferroni). Exemplo: G3 escrita vs sham; G3 escrita vs RC; G3 escrita vs G2; G4 vs G3.
- **Comparações exploratórias em grande número → Benjamini-Hochberg**, com $q = 0{,}05$. Testes exploratórios serão claramente identificados e não poderão, isoladamente, emitir um certificado.
- Para muitos contrastes possíveis entre condições, poderão ser usados intervalos simultâneos (ex.: **Scheffé**, desenvolvido para controlar simultaneamente todos os contrastes lineares, inclusive com tamanhos amostrais desiguais).

## 13. Tamanho amostral

**13.1 Piloto:** 3 células por condição, repetidas em pelo menos 2 momentos de fabricação, **sem pretensão confirmatória**. Estimará: desvio-padrão entre células; variância entre lotes; correlação intraclasse; taxa de falha; assimetria; magnitude provável do efeito. Com amostras pequenas, os pontos individuais devem ser apresentados.

**13.2 Confirmatório:** tamanho calculado **por simulação do modelo misto** com as estimativas do piloto, buscando poder $\geq 0{,}90$ para detectar $\beta_1 \geq \delta_G$ com $\alpha = 0{,}05$, incluindo: efeito aleatório de lote; efeito aleatório de célula; correlação entre medidas repetidas; taxa esperada de perda; ajuste de multiplicidade relevante.

> O número provisório de 15 células (5 por lote × 3 lotes) é um **mínimo organizacional, não uma justificativa definitiva de poder**.

O número final será arredondado para cima e acrescido da taxa de perda técnica estimada:

$$n_{\mathrm{recrutado}} = \frac{n_{\mathrm{analisável}}}{1 - p_{\mathrm{perda}}}$$

## 14. Dados ausentes

- **Por falha instrumental:** a célula poderá ser excluída da análise física daquela fase se nenhum dado válido tiver sido adquirido; o instrumento tiver saturado desde o início; houver perda comprovada do arquivo; o sensor essencial tiver falhado. **Permanecerá no conjunto técnico.**
- **Causados pela própria célula** (falha de SET/reset, instabilidade, abertura de circuito, degradação): **não** são dados aleatoriamente ausentes — são **resultados experimentais ou falhas funcionais**.
- Não será feita imputação simples de condutância pós-falha, ciclos não completados ou leituras interrompidas por segurança.

## 15. Outliers

Nenhuma observação será removida apenas porque está distante da média. Exclusão somente com causa técnica documentada (saturação do ADC; desconexão comprovada; erro de *timestamp*; vazamento; comando não aplicado; arquivo corrompido; falha de calibração), com critérios definidos **antes** da análise.

**Análise de sensibilidade obrigatória:** com todos os dados tecnicamente válidos; sem observações tecnicamente justificadas; com métodos robustos menos sensíveis a extremos. A conclusão deverá informar se depende ou não dessas escolhas.

## 16. Verificação dos modelos

Para cada análise: resíduos versus ajustados; distribuição dos resíduos; heterogeneidade da variância; observações influentes; autocorrelação temporal; não linearidade; estabilidade numérica; singularidade dos efeitos aleatórios; adequação da transformação.

Se as suposições não forem razoáveis: transformação logarítmica; variâncias diferentes por condição; erro-padrão robusto; bootstrap por célula ou lote; análise não paramétrica como sensibilidade; reformulação do modelo.

> **Não** será escolhido automaticamente um teste não paramétrico apenas porque um teste de normalidade produziu $p < 0{,}05$. A decisão considerará distribuição, resíduos, tamanho amostral e objetivo da análise. (O NIST mantém manual de métodos estatísticos para ciência e engenharia, incluindo desenho experimental, modelagem, estabilidade, confiabilidade e validação.)

## 17. Replicação entre lotes

Um resultado **não** receberá certificado com base em um único lote. Mínimo confirmatório: três lotes independentes; fabricação em dias distintos; registro dos materiais; repetição dos controles; mesmo protocolo congelado.

**Critério de consistência:** o efeito combinado atender ao critério confirmatório; todos os lotes com estimativa na mesma direção; nenhum lote com evidência forte de efeito oposto; heterogeneidade relatada; interação tratamento × lote não invalidando a generalização.

> Um efeito grande em um lote e ausente nos demais será classificado como **dependente do lote**, não como propriedade geral da célula.

## 18. Matriz final de decisão

| Certificado | Critério estatístico |
|---|---|
| **C1 — memória** | $\mathrm{IC}_{95\%,\mathrm{inferior}}(\Delta G_{G3} - \Delta G_{\mathrm{sham}}) > \delta_G$ **e** o modelo de estado superar resistor e RC em validação |
| **C2 — leitura** | $\mathrm{IC}_{90\%}(D_{\mathrm{read}}^{\mathrm{com\ sinal}}) \subset [-0{,}05;\,+0{,}05]$ (TOST) |
| **C3 — retenção** | Separação entre estados acima da margem funcional no tempo-alvo |
| **C4 — endurance** | $\mathrm{IC}_{95\%,\mathrm{inferior}}(W_N/W_0) > 0{,}80$ e taxa de falha abaixo do limite |
| **C5 — reset** | $\mathrm{IC}_{95\%,\mathrm{inferior}}(R_{\mathrm{reset}}) > 0{,}80$ e taxa de sucesso no limite pré-registrado |
| **Renormalização** | $\mathrm{IC}_{95\%,\mathrm{inferior}}(S) > 1$ sem perda funcional excessiva do estado forte |

## 19. Texto formal para o protocolo

> "Análise estatística: a célula será considerada a unidade experimental independente. Leituras e ciclos realizados na mesma célula serão tratados como medidas repetidas, e células produzidas no mesmo lote serão agrupadas hierarquicamente. O desfecho primário será a mudança relativa de condutância retida 60 segundos após o estímulo. A análise confirmatória utilizará modelo linear misto, com tratamento e tempo como efeitos fixos e lote e célula como efeitos aleatórios. Serão relatados tamanhos de efeito, intervalos de confiança de 95%, valores de $p$ exatos e dados individuais. O contraste primário utilizará nível bilateral de 5%. Comparações secundárias serão ajustadas pelo método de Holm. Equivalência da leitura será avaliada por TOST, com margem provisória de ±5%. O tamanho amostral confirmatório será calculado por simulação com poder mínimo de 90%, utilizando componentes de variância estimados no piloto. Nenhuma observação será excluída exclusivamente por sua magnitude. Exclusões exigirão causa técnica previamente definida e documentada."

---

## 20. Notas de revisão (achados da análise de 10/10/2026)

> *Seção acrescentada pela revisão. Não altera o texto do documento; lista correções e esclarecimentos a fazer antes do congelamento do confirmatório.*

**Forças que devem ser preservadas:** definição de $\delta$ (mata o "significativo porém inútil"); **TOST para leitura não destrutiva** (ausência de significância ≠ equivalência — erro clássico da literatura); análise "por intenção experimental" (impede sobrevivência seletiva); declaração honesta de que "15 células é mínimo organizacional, não justificativa de poder"; $\log S$ para razões; intervalos exatos/Wilson para poucas falhas; dados ausentes causados pela célula tratados como **resultados**; verificação de modelos sem troca automática para não paramétrico; critério de replicação entre lotes que nomeia explicitamente o "efeito de um lote só" como dependente do lote.

| ID | Achado | Prioridade | Ação recomendada |
|---|---|---|---|
| N-09 | **TOST com métrica não-negativa:** §6 aplica margem simétrica $[-0{,}05;\,+0{,}05]$ a $D_{\mathrm{read}} = \|G_N-G_0\|/G_0$, que nunca é negativa | P1 | Definir deriva **com sinal** $D_{\mathrm{signed}} = (G_N-G_0)/G_0$ para o TOST; manter $D_{\mathrm{read}}$ como magnitude para relato. *(Já corrigido na §6 e §18 desta transcrição com a marcação "com sinal"; confirmar na v1.1 do DOCX.)* |
| N-10 | **Unidade de $p_{\mathrm{falha}}$ ambígua** e critério possivelmente inatingível: com falha binária **por célula**, 0 falhas em 15 células dá IC exato superior ≈ **0,218** (Clopper-Pearson), muito acima de 0,10. Seriam necessárias ≈ **35 células sem nenhuma falha** (regra dos três: $3/n < 0{,}10$) | P1 | Declarar se $p_{\mathrm{falha}}$ é **por transição** (com IC que respeite a clusterização por célula — GEE ou modelo misto de frações de falha) ou **por célula** (exigindo amostra maior). Recomendação: transição com clusterização |
| N-11 | **$\delta_G = 0{,}20$ precisa de definição explícita:** diferença **absoluta** em unidades de $\Delta G_{\mathrm{ret}}$ entre G3-escrita e sham (não "20% relativo"), e coerência com a janela mínima $W \geq \log_{10}(1{,}5) \approx 0{,}176$ — se a diferença entre grupos precisa ser maior que a própria janela ON/OFF mínima, os dois limiares podem estar em tensão; a revisão pós-piloto deve reconciliá-los | P1 | Escrever na §4: "$\delta_G$ é a diferença absoluta $\beta_1$ em unidades de $\Delta G_{\mathrm{ret}}$"; checar no piloto se $\delta_G$ e a janela funcional são compatíveis com a escala real |
| N-12 | **Poder por simulação com piloto minúsculo:** 3 células × 2 momentos de fabricação estimam componentes de variância com imprecisão alta; com n=7–8 por grupo, detectar $\delta_G = 0{,}20$ exige desvio-padrão entre células ≲ **0,12** (aproximação z; simulação confirmará) | P2 | Prever **reestimativa amostral cega** (blinded SSR) após o primeiro lote confirmatório, com regra de decisão pré-especificada; usar limite superior do IC da variância na primeira simulação |
| N-13 | **Árvore de decisão se o poder for insuficiente** não está definida: se a simulação mostrar que 15 células não bastam, o que se faz? | P2 | pré-especificar: (a) aumentar células; (b) revisar $\delta_G$ **usando apenas dados do piloto, antes do congelamento**; (c) encerrar por inviabilidade. Nunca revisar δ após ver dados confirmatórios |
| N-14 | **Multiplicidade nos 10 critérios de H1:** são **conjuntivos** (todos obrigatórios) — um teste de união-interseção controla o erro de tipo I por construção, sem necessidade de ajuste adicional | P3 | Declarar isso na §5.2 para evitar pedidos de correção desnecessários de um revisor |
| N-15 | **$\tau$ (consolidação) e $\delta_{\mathrm{estado}}$ (retenção) continuam indefinidos** — ambos referenciados como "definidos no piloto" | P3 | Incluir na lista de congelamento (§21); resolve em conjunto com N-02 do doc 05 |

**Veredito da revisão:** documento de nível metodológico alto, alinhado com boas práticas de relato e com a ASA Statement. Os dois achados P1 (N-09, N-10) são correções técnicas pontuais, não redesenhos; N-10 tem consequência numérica direta sobre o desenho amostral e deve ser resolvido **antes** do cálculo de poder.

## 21. Lista de congelamento (pré-confirmatório)

> *Seção acrescentada pela revisão: consolida todos os limiares que precisam ser fixados antes da coleta confirmatória.*

| Item | Valor provisório atual | Quando congelar |
|---|---|---|
| $\delta_G$ (memória) | 0,20 (unidades absolutas de $\Delta G_{\mathrm{ret}}$) | Após piloto (N-11) |
| Janela funcional $G_{on}/G_{off}$ | ≥ 1,5 | Após piloto |
| $\delta_{\mathrm{read}}$ | ±5% (TOST, deriva com sinal) | Após piloto |
| $\delta_{\mathrm{estado}}$ (retenção) | *a definir* | Após piloto (N-15) |
| $\tau$ (consolidação) | *a definir* (sugestão: tempo para $\Delta G_{\mathrm{ret}}$ cair a 50% do inicial) | Após piloto (N-02/N-15) |
| $R_{\mathrm{reset}}$ mínimo | 0,80 | Após piloto |
| Endurance | 80% da janela; falha < 5% (unidade a definir — N-10) | Após piloto |
| $N$ de ciclos-alvo | *a definir* | Após piloto |
| Transformação primária ($\Delta G_{\mathrm{ret}}$ ou $\ln$-razão) | **RESOLVIDA (10/10/2026, doc 07):** log-razão $\ln(G_{60\,\mathrm{s}}/G_{\mathrm{base}})$, reportada em %ΔG | ✅ Congelado (ver N-16 para a tradução de δ) |
| Condições de armazenamento das 24 h | *a definir* | Antes do confirmatório (N-03 do doc 05) |
| Tamanho amostral final + taxa de perda | 15 células = mínimo organizacional | Por simulação no piloto (§13) |
| Modelo de $p_{\mathrm{falha}}$ (transição vs célula) | *a definir* | Antes do cálculo de poder (N-10) |

---

*Histórico:*
- *v1.0 (10/10/2026) — transcrição dos critérios estatísticos ANF1-STAT-01 com normalização de fórmulas.*
- *v1.0+r (10/10/2026) — marcações "com sinal" na §6 e §18 (N-09); seções 20 (notas N-09…N-15) e 21 (lista de congelamento) acrescentadas pela organização do repositório.*
