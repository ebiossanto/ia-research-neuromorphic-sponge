# Esponja Neuromórfica

> **Uma arquitetura de computação física onde a memória é matéria.**
> Cada "sinapse" é uma interface eletroquímica real; aprender é alterar fisicamente o material; lembrar é o material permanecer alterado; esquecer é um protocolo de redefinição.

**PROPONENTE:** Euzebio Soares Dos Santos · **Status:** Conceito formalizado e plano de pesquisa v1.0 · **Data:** Outubro de 2026

---

## 1. A ideia, em uma página

A computação de von Neumann separa processamento e memória, exigindo que a informação viaje a cada ciclo — e hoje isso consome mais energia do que o próprio cálculo. O cérebro faz o contrário: **processa onde memoriza**, com milhões de elementos baratos, lentos, analógicos e tolerantes a falhas.

A **Esponja Neuromórfica** propõe levar essa inversão ao hardware usando **matéria fluida e eletroquímica**:

- **Unidade básica — a célula ANF-1:** uma célula de dois terminais contendo uma interface de **metal líquido à base de gálio** dentro de um meio eletrolítico confinado. Sua condutância **depende do histórico elétrico** de estímulos: ela é, ao mesmo tempo, o resistor e a memória. Esse fenômeno — chaveamento resistivo com retenção — já foi demonstrado de forma confiável em dispositivos tubulares de EGaIn em escala de tempo biológica [1,2].
- **Rede — a esponja:** células ANF-1 são confinadas em microcâmaras de um *scaffold* poroso impresso em 3D (a "esponja estrutural"), formando uma matriz onde conexões fracas surgem e dissolvem localmente, em analogia com plasticidade sináptica.
- **Sistema — o cérebro híbrido:** a topologia de conexões é inspirada no conectoma público da mosca (*Drosophila melanogaster*): 139.255 neurônios revisados e mais de 50 milhões de sinapses [4,5]. Não para replicá-lo fisicamente — é inviável num primeiro protótipo — mas para **extrair motivos topológicos reduzidos** (pequeno mundo, modularidade regional) e organizá-los em módulos interconectados.
- **Ciclo de sono:** o sistema possui um protocolo de **redefinição periódica** (desconexão sensorial, pulso CA de baixa amplitude e drenagem de resíduos) que dissolva conexões fracas, preserva as fortes e restaura a plasticidade — formalizado experimentalmente como hipóteses de consolidação e "renormalização offline" (H2/H5).

## 2. Por que isso é uma boa ideia agora

| Condição | Fonte |
|---|---|
| Memristores de metal líquido com chaveamento repetível em escala de tempo biológica já existem e são publicados | Pershin et al., *Communications Materials* / arXiv:2508.15950 [1,2] |
| O conectoma completo de um cérebro inteiro está aberto ao público | FlyWire, *Nature*, out. 2024 [4,5] |
| Hidrogéis e eletrólitos aquosos de alto desempenho estão maduros | Joule, 2025 [7] |
| A indústria busca alternativas ao silício para aprendizado em tempo real com baixo consumo | Demanda global por IA de baixo consumo |

A proposta está no ponto certo da curva: **nem pura especulação, nem engenharia incremental** — é uma aposta verificável com um primeiro experimento pequeno e barato.

## 3. Estratégia: da visão à prova, em três degraus

A força do projeto está em reduzir uma visão ambiciosa a um experimento falseável:

1. **Prova de princípio (hoje): célula ANF-1.** Demonstrar que uma única célula confinada apresenta memória real (não explicável por capacitância, calor ou deriva), com leitura não perturbativa, retenção, apagamento controlado e repetibilidade. **Nenhum valor de tensão é assumido: tudo é mapeado experimentalmente.**
2. **Rede mínima:** módulos 2 × 2 e depois 4 × 4 executando uma tarefa temporal simples, superando controles sem plasticidade.
3. **Sistema escalado:** módulos regionais no *scaffold* 3D, integração com sensores tipo olho composto e ciclo de sono — apenas se os degraus anteriores forem aprovados por critérios objetivos (certificados C0–C6).

> **Princípio regulador do projeto:** cada alegação é ligada a um controle, uma métrica e um critério de refutação. A palavra "neuromórfica" é usada apenas para propriedades medidas — nunca para inferir cognição ou emoção.

## 4. Segurança e ambiente de trabalho

O protocolo físico envolve eletrólitos, potenciais acima da janela de estabilidade da água e materiais metálicos líquidos. **Não deve ser executado em ambiente doméstico.** Requer supervisão de pessoa qualificada, avaliação de risco químico e elétrico, ventilação, contenção secundária e descarte institucional. Regras de parada S1–S6 e checklist de operação constam do protocolo ([documentos/04-protocolo-celula-anf-1.md](documentos/04-protocolo-celula-anf-1.md)).

## 5. Estrutura do repositório

```
.
├── README.md                              ← este documento (a ideia)
├── documentos/
│   ├── 01-analise-e-revisao.md            ← análise crítica dos documentos originais
│   ├── 02-documento-de-continuidade.md    ← onde estamos, decisões, próximos marcos
│   ├── 03-documento-de-desenvolvimento.md ← roadmap técnico e backlog
│   ├── 04-protocolo-celula-anf-1.md       ← protocolo experimental (versão de trabalho)
│   ├── 05-plano-experimental-anf1-exp-01.md ← plano executável por fases + notas de revisão
│   ├── 06-criterios-estatisticos-anf-1.md  ← critérios estatísticos, δ, TOST, modelo misto
│   ├── 07-plano-analise-estatistica.md     ← plano de análise: piloto 45 células, contraste primário
│   └── originais/                         ← fonte histórica (DOCX + PDF)
└── .gitignore
```

## 6. Como acompanhar

- **Novos ao projeto:** leia este README e depois o [documento de continuidade](documentos/02-documento-de-continuidade.md).
- **Quer revisar a proposta:** comece pela [análise e revisão crítica](documentos/01-analise-e-revisao.md).
- **Vai construir algo:** vá direto ao [documento de desenvolvimento](documentos/03-documento-de-desenvolvimento.md) e ao [protocolo](documentos/04-protocolo-celula-anf-1.md).

## 7. Referências

1. Pershin, Y. V. et al. *EGaIn tube memristors offer reliable switching on a biological time scale.* Communications Materials, 2026 (arXiv:2508.15950).
2. Pershin, Y. V. et al. *EGaIn tube memristors…* arXiv:2508.15950, submetido em 21 ago. 2025.
3. Nature / Communications Materials. Relato de memristores tubulares de EGaIn com mecanismo de óxido interfacial e chaveamento repetível.
4. FlyWire. *Whole-brain connectome of an adult female Drosophila*: 139.255 neurônios revisados, mais de 50 milhões de sinapses.
5. Nature. *The FlyWire connectome collection*, publicada em 2 de outubro de 2024.
6. Aqueous Battery Consortium, Stanford. Estabilidade de eletrólitos e a referência termodinâmica de 1,23 V para eletrólise da água.
7. Li, C. et al. *Hydrophobic-unit-regulated hydrogel electrolytes…* Joule, 2025.
8. Documentos internos do projeto: `projeto_cerebro_neuromorfico_hibrido.pdf` e `Plano_de_Pesquisa_e_Protocolo_Celula_Neuromorfica.docx`, outubro de 2026.

---

*Documento vivo. Toda alteração material deve ser registrada em [02-documento-de-continuidade.md](documentos/02-documento-de-continuidade.md).*
