<div align="center">

# 🦾 LimbIA

**Mão robótica movida pelo músculo.**<br>
Uma Amazing Hand impressa em 3D, oito MG90S e um sensor de EMG numa
ESP32. Contraiu uma vez, a mão fecha; contraiu de novo, abre.

![Mão](https://img.shields.io/badge/m%C3%A3o-Amazing%20Hand%20%2B%208%C3%97%20MG90S-orange)
![Placa](https://img.shields.io/badge/placa-ESP32%20DevKit%20V1-blue)
![PlatformIO](https://img.shields.io/badge/build-PlatformIO-orange)
![Autoteste](https://img.shields.io/badge/autoteste-135%2F135%20na%20ESP32-brightgreen)
![Estado](https://img.shields.io/badge/estado-em%20bancada-yellow)

<img src="docs/img/amazing-hand-bancada.jpg" alt="Amazing Hand impressa em preto e laranja sobre a mesa, com dois servos por dedo, presa a um antebraço laranja aberto que mostra o PCA9685, a ESP32-C3 SuperMini, o pacote de baterias e o regulador de tensão" width="560"><br>
<sub><b>A mão na bancada, 17/11/2026.</b> Quatro dedos com dois MG90S cada; no
antebraço, o PCA9685 com os oito servos, a ESP32-C3 SuperMini, as baterias e o
regulador que dá os 5 V dos servos.</sub>

</div>

## Onde está

| | Situação |
| --- | --- |
| ✅ **Servos direto na ESP32, sem PCA9685** | 30/11: o pulso sai do PWM da própria placa, sem barramento I2C. Firmware gravado e respondendo; servos ainda não ligados nela |
| ✅ **A lógica, na placa** | autoteste na ESP32: **135 de 135** (regra dos dois servos, pulso, filtro, detector, calibração) |
| ✅ **Página sem internet** | rede aberta `LimbIA-mao`, portal cativo; gráfico, calibração, 8 sliders, CSV |
| ✅ **Filtro do EMG** | contração reconhecida em **86 ms**; rede de 120 pp e espigões de 2500 não tiram o repouso do lugar; **3,6 µs** por amostra na ESP32 |
| ⏳ **Calibração mecânica** | sentido de cada par A/B, centro de cada servo, curso até 90° |
| ⏳ **Músculo comandando a mão** | MyoWare lido na placa, mas ainda sem ensaio na pele com a mão ligada |

Cada iteração, com o previsto ao lado do medido, está no [diário](diario.md).

## Como funciona

```text
 MyoWare ──GPIO34──►  ESP32 DevKit V1  ──8 fios de sinal (PWM)──►  8× MG90S
  (antebraço)          filtro, detector,                            (2 por dedo)
                       calibração, Wi-Fi                                 ▲
                             │                          fonte de 5 V própria
                             ▼                          (só o GND em comum)
                 celular em "LimbIA-mao" → 192.168.4.1
```

**Dois servos por dedo.** Cada dedo da Amazing Hand é um mecanismo paralelo:
os dois servos girando em sentidos **opostos** fletem o dedo; girando no
**mesmo** sentido, abrem o dedo para o lado. Mandar o mesmo ângulo para os dois
torce o dedo em vez de fechá-lo. A regra, deduzida dos gestos oficiais e
conferida no autoteste:

```text
servo A = centro + flexão + abdução
servo B = centro − flexão + abdução
```

**O músculo alterna a mão.** Só a subida da contração troca o estado, com
800 ms de refratário. Segurar a contração não abre e fecha de novo.

**Filtro próprio, sem mexer no hardware:**

1. Hampel contra espigão de mau contato.
2. Notch de 60 e 120 Hz contra a rede.
3. Envelope lento (nível) e rápido (duração).
4. Histerese e 80 ms contínuos para valer.
5. Teto de artefato: uma pancada no eletrodo não conta como contração.

**O músculo só comanda depois de calibrar.** No boot os servos ficam soltos e
o EMG não move nada. A calibração pede "contraia" e "relaxe" até ter três
contrações boas e consistentes, calcula os limiares e faz uma **prova** com
mais três contrações, julgadas pelo mesmo detector que vai mover a mão. Só
então libera, e a mão vai ao **auto-home** (mão aberta). O caminho mais curto
leva ~37 s.

**O desenvolvedor move sempre.** Pela página ou pelo console, servo a servo
ou a mão inteira, a 30°/s, mesmo com o músculo travado.

## Ligação

| ESP32 DevKit V1 | Vai para |
| --- | --- |
| GPIO16 / GPIO17 | indicador A / B (fio laranja do servo) |
| GPIO18 / GPIO19 | médio A / B |
| GPIO21 / GPIO22 | anelar A / B |
| GPIO23 / GPIO25 | polegar A / B |
| GPIO34 (ADC1) | MyoWare SIG |
| 3V3 | MyoWare +Vs |
| GND | MyoWare GND **e GND da fonte dos servos** |

**Os servos têm alimentação própria.** O fio vermelho vai numa fonte de 5 V
de pelo menos 5 A, nunca na placa; o marrom, no GND dessa fonte. O GND da
fonte também vai no GND da ESP32: sem terra comum, o servo não entende o
pulso. No boot os 8 pinos ficam em 0, sem pulso, e nenhum servo se move.

Até 30/11 a mão rodava numa ESP32-C3 com os servos num PCA9685. O barramento
I2C travou a bancada por semanas, e a placa nova tirou ele do caminho. Essa
versão continua compilando (`amazing_c3`).

## A página

1. Ligue a mão.
2. No celular, entre na rede **`LimbIA-mao`** (aberta, sem senha).
3. A página abre sozinha. Se não abrir, digite **192.168.4.1**.

Sem internet, sem roteador, sem aplicativo. Nela ficam:

- a faixa **MÚSCULO TRAVADO/LIBERADO**;
- a lâmpada de **CONTRAÇÃO** e o gráfico do sinal com as linhas de disparo;
- a calibração guiada;
- Abrir mão, Fechar mão e Auto-home;
- os 8 servos um a um;
- a captura da leitura em CSV.

## Compilar e gravar

```powershell
pio run -e amazing_esp32 -t upload  # grava a ESP32 da mão
pio device monitor -b 115200        # console: ? mostra os comandos
pio run -e autoteste -t upload      # autoteste da lógica, sem hardware
```

Na USB sai também o Serial Plotter, a 50 linhas por segundo.

## Documentação

- [**08 — Amazing Hand**](docs/08-amazing-hand.md): tudo desta versão, com a
  pinagem completa, o filtro, a calibração, a página, o console e o roteiro do
  primeiro ensaio.
- [Diário](diario.md): cada passo, com previsto e medido.

## De onde veio

O LimbIA começou como a fusão do braço **INOVAWEEK**, do laboratório, com a
**LAD Robotic Hand V3.0**, de Adrian Duran (LAD Robotics): motores DC, sensores
de corrente e duas placas. Essa versão continua compilando
(`esp32dev`, `emg`) e está registrada em [docs/01 a 07](docs/01-heranca-inovaweek-e-lad.md)
e na tag `pausa-2026-10`. Do caminho ficaram a calibração por pessoa, o
autoteste que mede a lógica sem hardware e a regra de que o modo de falha
seguro é a mão parada.

## Crédito

**Amazing Hand**, da [Pollen Robotics](https://github.com/pollen-robotics/AmazingHand)
(Apache-2.0): a mão e o mecanismo paralelo dos dedos. **MyoWare**: o sensor de
EMG.

Projeto do laboratório [Jaspy](https://github.com/popliosemigod/Jaspy).
