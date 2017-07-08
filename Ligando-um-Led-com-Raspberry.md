# Ligando um Led com Raspberry 

Este tutorial vai permitir fazer os primeiros testes no raspbarry e entender o processo de compilar e executar um código em C que controla um desejado pino. O código 

```
#include <wiringPi.h>
#include <stdio.h>

#define LedPin 16 // GPIO 15
 
int main(void) {
        if(wiringPiSetup() == -1) { //Quando a inicialização do wiringPi falha uma mensagem é apresentada
                printf("Setup do wiringPi falhou!\n");
                return -1;
        }
 
        pinMode(LedPin, OUTPUT);
        while(1) {
                digitalWrite(LedPin, LOW);   //led on
                printf("led on\n");
                delay(1000);                 // espera  1 sec
                digitalWrite(LedPin, HIGH);  //led off
                printf("led off\n");
                delay(1000);                 // espera 1 sec
        }
        return 0;
}

```


# Referência 
* Fazendo um led piscar, http://www.admfactory.com/blinking-led-on-raspberry-pi-using-c/
* Pinagem do raspberry, https://pinout.xyz/pinout/wiringpi