# Irriga-o-autom-tica
// Tema: Agro forte, futuro sustentável
// Projeto: Irrigação inteligente com sensor de umidade de solo

int sensorUmidade = A0;
int releBomba = 7;
int ledVerde = 8;
int ledVermelho = 9;

int valorUmidade = 0;

void setup() {
  pinMode(releBomba, OUTPUT);
  pinMode(ledVerde, OUTPUT);
  pinMode(ledVermelho, OUTPUT);

  Serial.begin(9600);

  digitalWrite(releBomba, HIGH); // bomba desligada
}

void loop() {
  valorUmidade = analogRead(sensorUmidade);

  Serial.print("Umidade do solo: ");
  Serial.println(valorUmidade);

  // Quanto maior o valor, mais seco está o solo
  if (valorUmidade > 600) {
    digitalWrite(releBomba, LOW);   // liga a bomba
    digitalWrite(ledVermelho, HIGH);
    digitalWrite(ledVerde, LOW);

    Serial.println("Solo seco! Irrigando para fortalecer a produção.");
  } else {
    digitalWrite(releBomba, HIGH);  // desliga a bomba
    digitalWrite(ledVermelho, LOW);
    digitalWrite(ledVerde, HIGH);

    Serial.println("Solo úmido! Economizando água e protegendo o meio ambiente.");
  }

  delay(2000);
}
