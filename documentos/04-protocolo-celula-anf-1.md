# 04 — Protocolo Experimental da Célula ANF-1 (versão de trabalho)

> **Fonte autoritativa:** o documento assinado/original é `originais/Plano_de_Pesquisa_e_Protocolo_Celula_Neuromorfica.docx` (v1.0, 10/10/2026). Esta é a versão Markdown para trabalho diário e versionamento. Divergências entre as versões devem ser resolvidas a favor do DOCX até a emissão da v1.1 (pendência P-06).

**Aplicação:** prova de princípio em infraestrutura laboratorial.
**⚠️ Este protocolo NÃO deve ser executado em ambiente doméstico.** Requer supervisão de pessoa qualificada, avaliação de risco químico e elétrico, ventilação adequada, contenção secundária e descarte institucional (FDS de todos os materiais obrigatórias).

---

## 1. Escopo e princípio

Mede-se uma célula de dois terminais contendo uma **interface de metal líquido à base de gálio** e um **meio eletrolítico confinado**. Inicia-se com configuração interfacial simples e observável; a formulação dispersa/hidrogel é variante posterior (G4), porque acrescenta sedimentação, coalescência e heterogeneidade.

## 2. Variáveis

**Panorama por classe:**

| Classe | Variáveis |
|---|---|
| Independentes | Amplitude, polaridade, duração, intervalo, número de pulsos; frequência quando aplicável; composição; geometria; material do eletrodo; temperatura |
| Dependentes | Corrente, condutância, histerese, retenção, energia, tempo de transição, taxa de falha, temperatura, pH antes/depois, observações visuais |
| Controladas | Geometria, volume, lote, área de eletrodo, pressão mecânica, ambiente, tempo desde montagem, instrumento, taxa de amostragem |
| Confundidores | Aquecimento Joule, capacitância, polarização do eletrodo, bolhas, evaporação, vazamento, vibração, contato variável, deriva instrumental |

### 2.1 Variáveis de manipulação (VI)

| Código | Variável | Tipo | Definição operacional | Como controlar ou manipular | Como medir | Principal controle |
|---|---|---|---|---|---|---|
| VI-01 | Amplitude do pulso | Independente | Tensão aplicada durante escrita ou apagamento | Aplicar níveis progressivos dentro da janela operacional validada | Tensão efetivamente medida nos terminais | Mesmo tempo e número de pulsos, alterando apenas a amplitude |
| VI-02 | Duração do pulso | Independente | Tempo durante o qual o estímulo permanece aplicado | Utilizar pulsos curtos, médios e longos | *Timestamp* do sistema de aquisição | Mesma amplitude e mesmo intervalo entre pulsos |
| VI-03 | Número de pulsos | Independente | Quantidade de estímulos aplicada à célula | Aplicar 1, 2, 4, 8 e 16 pulsos | Contagem registrada automaticamente | Mesma amplitude, duração e intervalo |
| VI-04 | Intervalo entre pulsos | Independente | Tempo de repouso entre estímulos consecutivos | Programar intervalos curtos, médios e longos | *Timestamp* entre pulsos | Mesma dose elétrica total |
| VI-05 | Polaridade | Independente | Sentido do campo elétrico aplicado | Aplicar polaridade positiva, negativa ou alternada, quando permitido | Tensão medida com sinal | Condição com polaridade invertida |
| VI-06 | Frequência | Independente | Número de ciclos por segundo em estímulos alternados | Variar somente após determinar a janela operacional | Frequência efetivamente aplicada | Mesma amplitude RMS e mesma duração total |
| VI-07 | Dose elétrica | Independente derivada | Energia ou carga acumulada entregue à célula | Combinar amplitude, duração e número de pulsos | Carga $Q=\int I\,dt$ e energia $E=\int V I\,dt$ | Condições com mesma energia e formas de onda diferentes |
| VI-08 | Protocolo de reset | Independente | Procedimento usado para retornar ao estado de baixa condutância | Repouso, descarga passiva, pulso oposto ou sinal alternado | Condutância antes e depois do reset | Célula equivalente sem reset |
| VI-09 | Protocolo offline | Independente | Estímulo aplicado após a formação da memória | Aplicar o mesmo protocolo a estados fracos e fortes | Perda proporcional de condutância | Grupo treinado sem protocolo offline |
| VI-10 | Composição do meio | Independente experimental | Meio líquido ou gelificado em contato com o metal | Preparar formulações documentadas por lote | Massa, volume, pH e composição registrada | Meio sem componente ativo |
| VI-11 | Geometria da célula | Independente experimental | Distância, área e formato dos eletrodos e do canal | Fabricar células geometricamente padronizadas | Microscopia, paquímetro ou imagem calibrada | Mesma composição em geometria de referência |
| VI-12 | Material dos eletrodos | Independente experimental | Material que estabelece contato elétrico com a célula | Comparar eletrodos compatíveis selecionados | Registro do material, lote e área exposta | Mesmo eletrólito e mesma geometria |
| VI-13 | Configuração do metal líquido | Independente experimental | Interface contínua ou partículas dispersas | Comparar célula interfacial e célula dispersa | Imagem inicial e pós-teste | Célula sem metal líquido ativo |
| VI-14 | Temperatura | Independente experimental / controlada | Temperatura do ambiente e da célula durante o ensaio | Estabilizar o ambiente; quando for fator de interesse, variar em passos previamente definidos | Sensor térmico sincronizado junto à célula | Condição de referência à temperatura estável e registrada |

### 2.2 Variáveis de resposta (VD)

| Código | Variável de resposta | Definição operacional | Unidade ou indicador | Momento da medição | Critério inicial de interpretação |
|---|---|---|---|---|---|
| VD-01 | Corrente | Fluxo elétrico durante estímulo e leitura | A, mA ou µA | Continuamente | Deve permanecer dentro do limite de segurança e do instrumento |
| VD-02 | Condutância | Relação entre corrente e tensão na região de leitura | S, mS ou µS | Antes e depois de cada intervenção | Mudança deve superar ruído e deriva dos controles |
| VD-03 | Resistência | Inverso da condutância em condição válida de leitura | Ω, kΩ ou MΩ | Durante leitura de baixa amplitude | Usada para separar estados ON e OFF |
| VD-04 | Janela de memória | Separação entre estados de alta e baixa condutância | $W=\log_{10}(G_{on}/G_{off})$ | Depois de SET e RESET | Deve permanecer maior que a variabilidade de base |
| VD-05 | Histerese | Dependência da resposta em relação ao histórico da tensão | Área ou formato da curva I-V | Durante varreduras controladas | Deve superar resistor e circuito RC |
| VD-06 | Retenção | Persistência do estado depois da retirada do estímulo | Tempo e condutância residual | 1 s, 10 s, 60 s, 10 min, 1 h e 24 h | Estados devem continuar distinguíveis |
| VD-07 | Deriva de leitura | Alteração provocada por leituras repetidas | $D_{read}=\lvert G_N-G_0\rvert / G_0$ | Após sequência de leituras (ex.: 100) | Meta provisória inferior a 5% após 100 leituras, compatível com o sham |
| VD-08 | Tempo de chaveamento | Tempo necessário para atingir o estado-alvo | ms ou s | Durante SET e RESET | Deve ser reproduzível dentro do lote |
| VD-09 | Energia de escrita | Energia necessária para mudar o estado | J, mJ ou µJ | Por pulso e por transição | Comparar entre células e protocolos |
| VD-10 | Carga de escrita | Carga transferida durante a mudança | C, mC ou µC | Por pulso e por transição | Ajuda a distinguir efeitos de amplitude e duração |
| VD-11 | Endurance | Capacidade de repetir SET–RESET | Número de ciclos | Durante ensaio cíclico | Registrar degradação e taxa de falha |
| VD-12 | Taxa de falha | Proporção de transições que não atingem o critério | Percentual | Por bloco de ciclos | Deve ser pré-limitada no estudo confirmatório |
| VD-13 | Variabilidade intradispositivo | Variação entre ciclos da mesma célula | CV, desvio-padrão e intervalo | Após vários ciclos | Deve ser menor que a separação ON/OFF |
| VD-14 | Variabilidade interdispositivo | Variação entre células e lotes | CV e componentes de variância | Após ensaio de todos os lotes | Analisar com modelo hierárquico |
| VD-15 | Temperatura da célula | Aquecimento associado ao estímulo | °C e variação em relação à linha de base | Continuamente | Mudança elétrica não deve ser explicada apenas pelo aquecimento |
| VD-16 | Alteração de pH | Mudança química do meio | ΔpH | Antes e depois do ensaio | Mudança excessiva sugere reações parasitas |
| VD-17 | Formação de bolhas | Evidência visual de reação gasosa | Presença, contagem ou área observada | Durante e após estímulos | Aciona regra de parada |
| VD-18 | Seletividade offline | Remoção diferencial de estados fracos e fortes | Razão $S$ | Após protocolo offline | Evidência de seletividade se $S>1$ com intervalo de confiança excluindo 1 |
| VD-19 | Recuperação após reset | Proximidade do estado pós-reset ao estado inicial | Erro normalizado | Depois de cada reset | Não deve piorar progressivamente |
| VD-20 | Desempenho do modelo | Capacidade de prever respostas não usadas no ajuste | RMSE, MAE, AIC/BIC e resíduos | Na análise | Modelo com memória deve superar controles simples |

### 2.3 Variável primária do estudo confirmatório

$$\Delta G_{\mathrm{ret}} = \frac{G(t_{\mathrm{ret}}) - G_{\mathrm{base}}}{G_{\mathrm{base}}}$$

- **Definição:** mudança relativa de condutância que permanece após um intervalo fixo de retenção.
- **Tempo primário do piloto:** 60 s. Os demais tempos (imediato, 1 s, 10 s, 60 s, 10 min, 1 h e 24 h) são mantidos para construir a curva completa de retenção.
- **Justificativa:** é normalizada pelo estado inicial (permite comparar células com condutâncias basais diferentes), corresponde diretamente à resposta da hipótese H1 e é mensurável por leitura de baixa perturbação.

> **Princípio desta organização:** separar variáveis realmente manipuladas (VI), respostas observadas (VD), condições mantidas constantes e grupos de controle impede que efeitos térmicos, capacitivos ou instrumentais sejam interpretados prematuramente como memória neuromórfica.

## 3. Grupos de controle

### 3.1 Grupos G0–G12

| Grupo | Configuração | O que controla | Resultado esperado |
|---|---|---|---|
| G0 | Resistor comercial | Linearidade do sistema, aquisição e cálculo de energia | Resposta aproximadamente linear e sem memória |
| G1 | Circuito RC | Relaxação capacitiva e memória aparente de curta duração | Decaimento compatível com constante de tempo RC |
| G2 | Eletrólito e eletrodos sem metal líquido ativo | Polarização dos eletrodos, condução iônica e deriva química | Resposta do meio sem o mecanismo metálico proposto |
| G3 | Célula completa com interface simples | Hipótese principal de memória interfacial | Histerese, retenção e chaveamento acima dos controles |
| G4 | Célula com metal disperso ou hidrogel | Hipótese específica da "esponja neuromórfica" | Memória comparável ou superior a G3 |
| G5 | Célula completa sem pulso de escrita | Deriva espontânea | Ausência de mudança equivalente ao SET |
| G6 | Célula completa com pulso sham | Efeito da sequência de medição | Mudança compatível apenas com ruído e deriva |
| G7 | Mesmo estímulo com ordem temporal embaralhada | Dependência da sequência | Resposta diferente se houver memória temporal real |
| G8 | Mesma energia com amplitude e duração diferentes | Dependência da forma do estímulo | Determina se o efeito depende somente da energia |
| G9 | Célula treinada sem protocolo offline | Esquecimento espontâneo | Referência para medir o efeito específico do "sono" |
| G10 | Estado fraco e estado forte com protocolo idêntico | Seletividade da renormalização | Maior perda proporcional no estado fraco |
| G11 | Célula aquecida sem escrita equivalente | Efeito puramente térmico | Mudança elétrica explicável ou não pela temperatura |
| G12 | Replicação em lote independente | Robustez de fabricação | Efeito reproduzido fora do lote original |

### 3.2 Mapa hipóteses × controles

| Hipótese | Variável manipulada | Resposta principal | Controles indispensáveis | Critério de refutação |
|---|---|---|---|---|
| H1: existe memória física | Sequência e amplitude dos estímulos | Histerese, condutância e retenção | G0, G1, G2, G5 e G6 | Resistor ou RC explica igualmente os dados |
| H2: repetição consolida o estado | Número de pulsos | Retenção e janela de memória | Mesma energia, controle térmico e G8 | Maior retenção desaparece após controlar temperatura e energia |
| H3: a leitura é pouco destrutiva | Número de leituras | Deriva $D_{read}$ | Sham sem leitura e diferentes amplitudes de leitura | Deriva excede o limite pré-registrado |
| H4: existe reset controlável | Forma do protocolo de reset | Recuperação do estado inicial | Repouso sem reset e célula não submetida ao SET | Reset causa apenas dano ou mudança irreversível |
| H5: o protocolo offline é seletivo | Presença do protocolo offline | Razão de seletividade $S$ | G9 e G10 | Intervalo de confiança de $S$ inclui 1 |
| H6: há utilidade computacional | Estado físico das células | Desempenho em tarefa temporal | Resistor, RC, sinais embaralhados e rede sem plasticidade | Desempenho não supera os controles em teste independente |

## 4. Amostragem e replicação

- **Variável primária do estudo confirmatório:** $\Delta G_{\mathrm{ret}}$ medido a 60 s (ver §2.3).
- Piloto técnico: 3 células por condição (apenas ajuste de faixa e variabilidade).
- Confirmatório: ≥ 3 lotes independentes × 5 células/lote = **mínimo 15 células**; recálculo de tamanho amostral com efeito e variância do piloto.
- Ordem randomizada por célula; análise com identificadores cegos.
- Nenhuma exclusão sem regra prévia. Vazamento, circuito aberto inicial, falha de sensor ou violação de segurança = exclusões técnicas registradas.

## 5. Infraestrutura obrigatória

Fonte/potenciostato com limite de corrente programável e desligamento automático · medidor de corrente compatível · ADC com timestamp · sensor térmico sincronizado · câmera (idealmente microscopia simples) · pHmetro quando aplicável · célula transparente vedada em bandeja não condutiva · intertravamento físico, fusível e botão de parada · computador com script versionado que salva dados brutos e gera hashes.

## 6. Preparação e rastreabilidade (antes de cada célula)

1. ID único: `ANF1-AAAA-MM-DD-Lxx-Cxx`.
2. Registrar operador, data, lote, geometria, dimensões, eletrodos, instrumento, calibração.
3. Fotografar célula vazia, preenchida e conectada.
4. Medir resistência de isolamento, continuidade dos cabos e ruído com entrada protegida.
5. Configurar limites de corrente, temperatura e carga total — definidos pela avaliação de risco, **não** pelos valores antigos de SET/RESET.
6. Salvar protocolo e arquivo de parâmetros antes do ensaio; não editar retroativamente.

## 7. Sequência experimental

| Etapa | Conteúdo | Critério/observação |
|---|---|---|
| **A. Qualificação** | G0 e G1 na taxa de amostragem prevista; linearidade V/I, ruído, resposta temporal, energia; ensaio *sham* (comandos registrados, sem estímulo) | Erro dentro de spec; sham sem deriva |
| **B. Linha de base** | Acondicionamento; 60 s sem estímulo; leituras bipolares muito baixas (região linear); estimar G0, ruído, deriva | Interromper se: corrente anômala, aquecimento progressivo, alteração visual |
| **C. Janela de leitura** | Escada de pequenas amplitudes randomizadas com repouso; retorno à amplitude mínima após cada bloco | **Vread** = maior amplitude sem alteração relevante. Critério provisório: deriva normalizada < 5% após 100 leituras e ≤ 3σ do sham (valor congelado no confirmatório) |
| **D. Mapeamento de escrita** | Grade progressiva: D1 amplitude, D2 duração, D3 pulsos (1,2,4,8,16), D4 intervalo, D5 polaridade. Um nível por vez, começando na menor energia mensurável | **Não usar +1,5 V/−2,5 V automaticamente**: 1,23 V é referência termodinâmica da água, não limite operacional universal |
| **E. Retenção** | Estados baixo/médio/alto; leitura não perturbativa em: imediato, 1 s, 10 s, 60 s, 10 min, 1 h, 24 h + temperatura | Ajustar exponencial, bi-exponencial, lei de potência, fracionário; escolher por validação externa e parcimônia |
| **F. Reset** | Ordem: repouso → curto-circuito controlado/descarga passiva → pulsos opostos → AC na janela caracterizada. Limite de carga e temperatura por protocolo | Reset válido restaura sem deteriorar a janela ON/OFF |
| **G. Endurance** | Blocos crescentes SET–READ–RESET–READ com inspeção periódica | Parar se: vazamento, gás, aumento térmico, deriva irreversível, degradação abrupta |
| **H. Consolidação/sono** | Estados com 1, 4, 16 pulsos; repouso igual; protocolo offline idêntico; perda relativa de condutância | Seletividade: perda proporcional do estado fraco > forte, IC da razão excluindo 1 |

## 8. Regras de parada

| Código | Evento | Ação |
|---|---|---|
| S1 | Temperatura acima do limite | Cortar estímulo, aquisição passiva, registrar |
| S2 | Bolhas, variação volumétrica, odor, fumaça, mudança de cor | Desenergizar; tratar como ocorrência química |
| S3 | Vazamento / perda de vedação | Desenergizar, conter, descarte institucional |
| S4 | Corrente no limite além do tempo de tolerância | Interromper pulso; marcar evento de *compliance* |
| S5 | Ruído, saturação do ADC, falha do sensor térmico | Invalidar sequência; corrigir instrumentação |
| S6 | Dano irreversível após reset | Encerrar endurance; inspeção pós-teste |

## 9. Estrutura mínima dos dados

`timestamp_s`, `device_id`, `lot_id`, `phase` (baseline/read/set/rest/reset/endurance), `command_voltage_V`, `measured_voltage_V`, `current_A`, `temperature_C`, `event_code`, `protocol_hash` (SHA-256), `raw_file_hash` (SHA-256).

## 10. Métricas

- Condutância `G = I/V` fora da região dominada por ruído, com tratamento explícito de V ≈ 0.
- Janela de memória `W = log10(Gon/Goff)`.
- Deriva de leitura `Dread = |GN − G0|/G0`.
- Energia por evento `E = ∫V(t)I(t)dt`.
- Retenção: tempo até a janela cair abaixo do limite pré-registrado.
- Variabilidade: coeficiente de variação + modelo hierárquico por lote.
- Seletividade do sono `S = (ΔGfraca/Gfraca)/(ΔGforte/Gforte)`.
- Comparação de modelos: validação cruzada por célula/lote, erro preditivo, AIC/BIC, resíduos.
- Relatar estimativas, IC e dados individuais — não apenas p-valores.

## 11. Certificados de aprovação da célula

| Certificado | Critério mínimo inicial |
|---|---|
| **C0 — Proveniência** | Metadados completos, protocolo fechado, dados brutos e hashes verificáveis |
| **C1 — Memória** | Modelo com estado supera resistor/RC em dados de teste; efeito repetido em 3 lotes |
| **C2 — Leitura** | Após 100 leituras, Dread abaixo do limite congelado e compatível com sham |
| **C3 — Retenção** | Estados distinguíveis além do ruído no horizonte da aplicação |
| **C4 — Endurance** | Taxa de falha e degradação dentro do limite no número-alvo de ciclos |
| **C5 — Reset** | Restauração repetível sem dano acumulativo dominante |
| **C6 — Segurança** | Nenhuma violação de S1–S6 nas condições aprovadas |

**Avanço para a matriz 2×2:** exige C0, C1, C2, C3, C5 e C6. C4 pode ser provisório, com degradação modelada. Se a célula dispersa falhar mas a interface simples funcionar, o projeto segue com arquitetura modular interfacial.

## 12. Checklist antes de energizar

☐ Avaliação de risco aprovada · ☐ Contenção secundária instalada · ☐ Vedação inspecionada · ☐ Limites programados · ☐ Sensor térmico ativo · ☐ Aquisição salvando · ☐ Câmera ativa · ☐ Parada física acessível · ☐ Plano de descarte disponível

**Resultado:** ☐ Célula aprovada ☐ Reprovada ☐ Ensaio interrompido por segurança ☐ Dados válidos ☐ Dados inválidos por falha instrumental
**Assinatura do operador:** ________________ **Data:** ____/____/______

---

*Histórico:*
- *v1.0 (10/10/2026) — transcrição fiel do DOCX original para Markdown, sem alteração de conteúdo técnico.*
- *v1.1-rascunho (10/10/2026) — adendo: tabelas expandidas de variáveis independentes (VI-01…VI-14) e de resposta (VD-01…VD-20), grupos de controle G0–G12, mapa hipóteses × controles (H1–H6) e variável primária ΔG_ret (60 s). Pendente de incorporação ao DOCX na v1.1 formal (P-06).*
