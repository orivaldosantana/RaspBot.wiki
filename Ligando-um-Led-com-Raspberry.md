# Introdução

Este tutorial apresenta um exemplo simples de como usa programação em C no raspbarry, o processo de compilar e executar um código que controla um desejado pino. O código a seguir, usa a biblioteca *WirinPi.h* como interface GPIO para realizar a comunicação com GPIO 15. A equivalência entre os pinos no hardware (placa) e os identificadores usados pela *WiringPi* pode ser vista no link a seguir:  
* https://pinout.xyz/pinout/wiringpi 


# Montagem 

Ilustração da montagem em Fritzing: 

![Montagem em protoboard](http://www.admfactory.com/wp-content/uploads/2017/03/BlinkingLED08.png)

Fotos 
* Montagem em protoboard com o led aceso, https://goo.gl/photos/6rC8bYBcSoov21kW7 
* Montagem em protoboard com o led apagado, https://goo.gl/photos/hQMo2SB4yGaAMfZf8

Video do funcionamento
* https://goo.gl/photos/XCeyUBVL1agsjkpbA


# Exemplo de Código 

```C
#include <wiringPi.h>
#include <stdio.h>

#define LedPin 0 // Pin 11 - WiringPi 0 - BCM 17 - GPIO 17
 
int main(void) {
        if(wiringPiSetup() == -1) { //Quando a inicialização do wiringPi falha 
                // uma mensagem é apresentada
                printf("Setup do wiringPi falhou!\n");
                return -1;
        }
 
        pinMode(LedPin, OUTPUT);
        while(1) {
                digitalWrite(LedPin, LOW);   //led off
                printf("led off\n");
                delay(1000);                 // espera  1 sec
                digitalWrite(LedPin, HIGH);  //led on
                printf("led on\n");
                delay(1000);                 // espera 1 sec
        }
        return 0;
}
```
# Executando 

Compilando 
```
 gcc teste_led.c -o led -lwiringPi
```

Executando 
```
sudo ./led 
```

# Referências 
* Fazendo um led piscar, http://www.admfactory.com/blinking-led-on-raspberry-pi-using-c/
* Pinagem do raspberry, https://pinout.xyz/pinout/wiringpi
* WirinPi, http://wiringpi.com/