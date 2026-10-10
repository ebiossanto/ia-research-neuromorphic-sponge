# 04 — Protocolo Experimental da Célula ANF-1 (versão de trabalho)

> **Fonte autoritativa:** o documento assinado/original é `originais/Plano_de_Pesquisa_e_Protocolo_Celula_Neuromorfica.docx` (v1.0, 10/10/2026). Esta é a versão Markdown para trabalho diário e versionamento. Divergências entre as versões devem ser resolvidas a favor do DOCX até a emissão da v1.1 (pendência P-06).

**Aplicação:** prova de princípio em infraestrutura laboratorial.
**⚠️ Este protocolo NÃO deve ser executado em ambiente doméstico.** Requer supervisão de pessoa qualificada, avaliação de risco químico e elétrico, ventilação adequada, contenção secundária e descarte institucional (FDS de todos os materiais obrigatórias).

---

## 1. Escopo e princípio

Mede-se uma célula de dois terminais contendo uma **interface de metal líquido à base de gálio** e um **meio eletrolítico confinado**. Inicia-se com configuração interfacial simples e observável; a formulação dispersa/hidrogel é variante posterior (G4), porque acrescenta sedimentação, coalescência e heterogeneidade.

## 2. Variáveis

| Classe | Variáveis |
|---|---|
| Independentes | Amplitude, polaridade, duração, intervalo, número de pulsos; frequência quando aplicável; composição; geometria; material do eletrodo; temperatura |
| Dependentes | Corrente, condutância, histerese, retenção, energia, tempo de transição, taxa de falha, temperatura, pH antes/depois, observações visuais |
| Controladas | Geometria, volume, lote, área de eletrodo, pressão mecânica, ambiente, tempo desde montagem, instrumento, taxa de amostragem |
| Confundidores | Aquecimento Joule, capacitância, polarização do eletrodo, bolhas, evaporação, vazamento, vibração, contato variável, deriva instrumental |

## 3. Grupos mínimos

| Grupo | Montagem | Finalidade |
|---|---|---|
| G0 | Resistor comercial na faixa esperada | Validar aquisição, análise e energia |
| G1 | Circuito RC com constante de tempo semelhante | Excluir memória aparente puramente capacitiva |
| G2 | Célula com eletrólito, sem metal líquido ativo | Medir contribuição do eletrólito e eletrodos |
| G3 | Célula completa com interface simples | **Teste principal** |
| G4 | Célula gelificada ou dispersa | Somente após G3; testa a hipótese da esponja |

## 4. Amostragem e replicação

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

*Histórico: v1.0 (10/10/2026) — transcrição fiel do DOCX original para Markdown, sem alteração de conteúdo técnico.*
