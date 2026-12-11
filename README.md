# VitalSign — Modelos UPPAAL

Modelos em autômatos temporizados (UPPAAL 5.0.0) do **VitalSign**, desenvolvidos
para o trabalho da disciplina de Engenharia de Software do PPGI/UnB.

## O sistema

O VitalSign é um monitor de sinais vitais de baixo custo composto por:

- um **ESP32** com os sensores MAX30102 (frequência cardíaca e SpO₂) e
  MLX90614 (temperatura);
- um **servidor Flask**, que recebe as leituras por HTTP;
- um **painel web**, atualizado pelo servidor via WebSocket.

Após cerca de 12 s de inicialização, o ESP32 lê os três sinais e os envia ao
servidor a cada 5 s. O servidor rejeita a leitura com HTTP 400 se algum valor
estiver fora das faixas aceitáveis; caso contrário, classifica o estado geral
em *normal*, *atenção* ou *crítico* (o pior entre os três sinais) e atualiza o
painel. O painel exibe "Sensor offline" quando passa mais de 15 s sem dados.

**Objetivo do trabalho:** modelar o comportamento do sistema existente,
verificar seus principais requisitos e identificar situações que os testes do
protótipo não cobriram.

## Estrutura

```
vitalsign-uppaal/
├── README.md
├── parte1-modelo/
│   └── monitor_vitalsign.xml      # modelo + consultas P1–P17
├── parte2-padroes/
│   ├── padrao_absence.xml         # PP1, PP2
│   ├── padrao_universality.xml    # PP3, PP10
│   ├── padrao_existence.xml       # PP4
│   ├── padrao_response.xml        # PP5–PP8
│   └── padrao_recurrence.xml      # PP9
└── resultados/
    └── verificacao.txt            # saída do verifyta para os seis arquivos
```

Os arquivos da Parte II usam o mesmo modelo da Parte I; muda apenas o
conjunto de consultas, agrupadas pelo padrão de especificação.

## Autômatos

O sistema é `system Paciente, ESP, Servidor, Painel;`, sincronizado pelos
canais `ler`, `enviar`, `resp_ok`, `resp_erro`, `falha` e `emitir`.

- **Paciente** — ambiente: a cada leitura (`ler?`) escolhe qualquer combinação de níveis (NORMAL, ATENCAO, CRITICO, INVALIDO) para SpO₂, BPM e temperatura.
- **ESP** — ESP32: inicializa (`T_INIT` = 12 s), lê os sensores, envia ao servidor, trata resposta OK, rejeição ou falha de rede (`S4_Erro`) e espera `PERIODO` = 5 s antes da próxima leitura, sem reenviar.
- **Servidor** — Flask: recebe o envio (podendo falhar), valida o pacote (`Rejeitado` → HTTP 400), analisa o nível global e emite o estado ao painel (`S5_Normal`, `S6_Atencao`, `S7_Critico`).
- **Painel** — painel web: exibe Normal, Atencao ou Critico conforme o nível recebido e passa a `SensorOffline` após `T_OFFLINE` = 15 s sem dados (relógio `w`).

## Propriedades

Resultados obtidos com `verifyta` (UPPAAL 5.0.0). ✅ = satisfeita, ❌ = violada.

### Parte I — `parte1-modelo/monitor_vitalsign.xml`

Na Parte I as propriedades foram escritas a partir dos requisitos R1–R8 (a
origem); a classificação por padrão e escopo é feita na Parte II. A coluna
"Padrão (Parte II)" indica a propriedade correspondente, quando existe.

| ID | Origem | Consulta | Padrão (Parte II) | Resultado |
|----|--------|----------|-------------------|-----------|
| P1 | R1 | `A[] not deadlock` | PP1 — Absence, Globally | ✅ |
| P2 | R7 | `E<> ESP.S4_Erro` | — | ✅ |
| P3 | R4 | `E<> Painel.Critico` | — | ✅ |
| P4 | R8 | `E<> Painel.SensorOffline` | — | ✅ |
| P5 | R4 | `A[] (Servidor.S5_Normal imply (spo2 == NORMAL && bpm == NORMAL && temp == NORMAL))` | — | ✅ |
| P6 | R4 | `A[] (Servidor.S6_Atencao imply (spo2 != CRITICO && bpm != CRITICO && temp != CRITICO && (spo2 == ATENCAO \|\| bpm == ATENCAO \|\| temp == ATENCAO)))` | — | ✅ |
| P7 | R4 | `A[] (Servidor.S7_Critico imply (spo2 == CRITICO \|\| bpm == CRITICO \|\| temp == CRITICO))` | PP3 — Universality, Globally | ✅ |
| P8 | R3 | `A[] (Servidor.S3_Analise imply (spo2 != INVALIDO && bpm != INVALIDO && temp != INVALIDO))` | PP2 — Absence, Globally | ✅ |
| P9 | R5 | `(critico && Servidor.S3_Analise) --> Painel.Critico` | PP6 — Response, Globally | ✅ |
| **P10** | R5 | `critico --> Painel.Critico` | PP7 — Response, Globally | ❌ |
| P11 | R5 | `E<> (Servidor.Rejeitado && (spo2 == CRITICO \|\| bpm == CRITICO \|\| temp == CRITICO))` | — | ✅ |
| P12 | R6 | `A[] (Painel.Recebido imply t_leitura <= T_LAT + T_PROC)` | PP8 — Response de tempo real, Globally | ✅ |
| P13 | R2 | `A[] (leu imply t_leitura <= CICLO_MAX)` | PP9 — Recurrence de tempo real, After Q | ✅ |
| P14 | R7 | `ESP.S4_Erro --> ESP.S1_LendoDados` | PP5 — Response, Globally | ✅ |
| P15 | R8 | `A[] ((recebeu && t_dado > T_OFFLINE) imply Painel.SensorOffline)` | PP10 — Universality, After Q | ✅ |
| P16 | R8 | `A[] (Painel.SensorOffline imply t_dado >= T_OFFLINE)` | — | ✅ |
| P17 | R2 | `E<> (t_leitura > CICLO_MAX - 1)` | — | ✅ |

Requisitos (do artigo): R1 o sistema nunca para de monitorar; R2 o intervalo
entre leituras é limitado; R3 o servidor só analisa leituras válidas; R4 o
estado exibido corresponde aos sinais lidos; R5 toda leitura crítica é exibida
como estado crítico; R6 uma leitura aceita aparece no painel em até 3 s; R7
após uma falha de envio o ESP32 volta a ler; R8 o painel indica "Sensor
offline" após mais de 15 s sem dados, e somente nesse caso.

### Parte II — `parte2-padroes/`

Propriedades reescritas segundo o catálogo de padrões de Vogel et al. (2022).

| ID | Padrão | Escopo | Origem | Consulta | Arquivo | Resultado |
|----|--------|--------|--------|----------|---------|-----------|
| PP1 | Absence | Globally | P1 | `A[] not deadlock` | `padrao_absence.xml` | ✅ |
| PP2 | Absence | Globally | P8 | `A[] not (Servidor.S3_Analise && (spo2 == INVALIDO \|\| bpm == INVALIDO \|\| temp == INVALIDO))` | `padrao_absence.xml` | ✅ |
| PP3 | Universality | Globally | P7 | `A[] (Servidor.S7_Critico imply (spo2 == CRITICO \|\| bpm == CRITICO \|\| temp == CRITICO))` | `padrao_universality.xml` | ✅ |
| PP4 | Existence | Globally | nova | `A<> ESP.S1_LendoDados` | `padrao_existence.xml` | ✅ |
| PP5 | Response | Globally | P14 | `ESP.S4_Erro --> ESP.S1_LendoDados` | `padrao_response.xml` | ✅ |
| PP6 | Response | Globally | P9 | `(critico && Servidor.S3_Analise) --> Painel.Critico` | `padrao_response.xml` | ✅ |
| **PP7** | Response | Globally | P10 | `critico --> Painel.Critico` | `padrao_response.xml` | ❌ |
| PP8 | Response de tempo real (3 s) | Globally | P12 | `A[] (Painel.Recebido imply t_leitura <= T_LAT + T_PROC)` | `padrao_response.xml` | ✅ |
| PP9 | Recurrence de tempo real (9 s) | After Q (Q = primeira leitura) | P13 | `A[] (leu imply t_leitura <= CICLO_MAX)` | `padrao_recurrence.xml` | ✅ |
| PP10 | Universality | After Q (Q = primeiro dado recebido) | P15 | `A[] (recebeu imply (t_dado > T_OFFLINE imply Painel.SensorOffline))` | `padrao_universality.xml` | ✅ |

## Resultado principal

Das 17 propriedades da Parte I, 16 são satisfeitas; na Parte II, 9 de 10. A
única violada é a mesma nas duas partes: **P10 / PP7 — nem toda leitura crítica
chega ao painel** (`critico --> Painel.Critico`). Há dois motivos:

1. **Falha de rede.** Se o envio de uma leitura crítica falha e a leitura
   seguinte é normal, o painel nunca mostra o estado crítico. Como o intervalo
   sem dados pode ficar abaixo de 15 s, nem o aviso "Sensor offline" aparece.
2. **Rejeição da leitura inteira (P11).** Se um sinal está crítico mas outro é
   inválido (por exemplo, por mau posicionamento do sensor), o servidor rejeita
   a leitura toda com HTTP 400 e o valor crítico é descartado.

A P9/PP6 mostra que o problema não está na análise: toda leitura crítica que
chega a ser analisada pelo servidor é exibida corretamente.

## Como reproduzir

**Pela interface gráfica**

1. Abra o arquivo `.xml` no UPPAAL 5.0.0.
2. Vá à aba **Verifier**; as consultas já estão salvas no arquivo.
3. Selecione as consultas e clique em **Check**. Para ver o contraexemplo da
   P10/PP7, ative *Options → Diagnostic Trace* e abra o trace no *Simulator*.

**Pela linha de comando**

```powershell
& "C:\Program Files (x86)\UPPAAL-5.0.0\bin\verifyta.exe" -q parte1-modelo\monitor_vitalsign.xml
```

Repita para cada arquivo de `parte2-padroes\`. A saída de referência está em
[`resultados/verificacao.txt`](resultados/verificacao.txt).

## Referência

- Vogel, T. et al. (2022). *A Property Specification Pattern Catalog for
  Real-Time System Verification with UPPAAL*.
#   v i t a l s i g n - u p p a a l  
 