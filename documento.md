## Carga e Descarga de Capacitor

Este projeto demonstra o comportamento de **carga e descarga de um capacitor** em um circuito **RC (Resistor-Capacitor)**, utilizando o **Arduino** como ferramenta de medição e coleta de dados.  
A análise é feita através de gráficos da tensão sobre o **capacitor (Vc)** e sobre o **resistor (Vr)** ao longo do tempo.

## Circuito no Tinkercad

Você pode acessar o projeto diretamente neste link:  
 [Circuito RC no Tinkercad](https://www.tinkercad.com/things/lg9Nf5lr9pS/editel?returnTo=%2Fdashboard%2Fdesigns%2Fcircuits)

 ## Montagem do Circuito

A montagem é composta por:
- 1x Arduino UNO  
- 2x Resistores  
- 1x Capacitor eletrolítico  
- Jumpers e protoboard
- 1 interruptor

O Arduino faz leituras da tensão no capacitor por meio de uma entrada analógica (A0), calculando também a tensão no resistor por diferença.

 **Imagem do circuito montado no Tinkercad:**

<img width="1280" height="488" alt="proj" src="https://github.com/user-attachments/assets/6b435928-5669-44f4-9f10-603589475892" />


##  Código Utilizado

```cpp
const int PINO = A0;
const int N_AMOSTRAS = 30;            // amostras por leitura
const unsigned long INTERVAL_MS = 100; // intervalo entre blocos
const int JANELA_MEDIA = 10;          // janela da média deslizante

float mediaVc[JANELA_MEDIA];
int indice = 0;
bool bufferCheio = false;

void setup() {
  Serial.begin(9600);
  analogReference(DEFAULT);
  delay(300);

  Serial.println("tempo_ms,Vc_V,Vr_V");
}

float mediaDeslizante(float novoValor) {
  mediaVc[indice] = novoValor;
  indice = (indice + 1) % JANELA_MEDIA;

  if (indice == 0) bufferCheio = true;

  int limite = bufferCheio ? JANELA_MEDIA : indice;
  float soma = 0;
  for (int i = 0; i < limite; i++) soma += mediaVc[i];
  return soma / limite;
}

void loop() {
  unsigned long t = millis();

  long soma = 0;
  for (int i = 0; i < N_AMOSTRAS; i++) {
    soma += analogRead(PINO);
    delay(2);
  }

  float valorMedio = (float)soma / N_AMOSTRAS;
  float Vc = valorMedio * 5.0 / 1023.0;

  // aplica média deslizante para suavizar em forma de reta
  float Vc_filtrado = mediaDeslizante(Vc);

  // Vr segue a diferença linear em relação a Vc
  float Vr = 5.0 - Vc_filtrado;

  Serial.print(t);
  Serial.print(",");
  Serial.print(Vc_filtrado, 4);
  Serial.print(",");
  Serial.println(Vr, 4);

  delay(INTERVAL_MS);
}
```



## Gráfico de Carga no Capacitor ( C)
<img width="588" height="435" alt="gc" src="https://github.com/user-attachments/assets/b512003a-f81a-4c9b-862e-c1b600f04e58" />

## Gráfico de Descarga no Resistor 

<img width="584" height="431" alt="gr" src="https://github.com/user-attachments/assets/1bd4bd89-9566-4b0e-ad47-8ada798e6ffa" />

## Gráfico de Comparação 

<img width="564" height="427" alt="compara" src="https://github.com/user-attachments/assets/3e1883f5-25c6-44ee-b740-35adfcd8f760" />


## Montagem Física 
<img src="https://github.com/user-attachments/assets/86bb6822-3e28-4ca8-92f0-0f5333717b67" alt="dd" width="400"/>


## Gráficos reais do Teste Físico

<img width="693" height="430" alt="Captura de tela 2025-10-22 120911" src="https://github.com/user-attachments/assets/74cf1c33-54ff-420b-8da7-22fa96f6b04a" />

<img width="693" height="429" alt="Captura de tela 2025-10-22 120925" src="https://github.com/user-attachments/assets/eb0fbc85-a193-48c6-8cd6-09f2d69a38cb" />

<img width="648" height="428" alt="Captura de tela 2025-10-22 120948" src="https://github.com/user-attachments/assets/8ae2d7f3-c850-4484-869c-52b9a6188046" />



