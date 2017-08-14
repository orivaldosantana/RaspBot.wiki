# Introdução

Este tutorial explica como fazer um teste de funcionamento de um servo motor. A biblioteca `wiringPi.h` e a `softPwm.h` são usadas para interagir com o hardware. 

# Montagem 

# Código 

```C
#include <wiringPi.h>
#include <softPwm.h>
#include <stdio.h>

#define ServoPin 1 // GPIO 18

 
int main(void) {
        if(wiringPiSetup() == -1) { //Quando a inicialização do wiringPi falha 
                // uma mensagem é apresentada
                printf("Setup do wiringPi falhou!\n");
                return -1;
        }
        int minValue = 23; 
	int v = minValue; 
	int maxValue = 123; 
        softPwmCreate(ServoPin,minValue,maxValue);
        pinMode(ServoPin, PWM_OUTPUT);
	pwmSetMode(PWM_MODE_MS); 
	pwmSetClock(384); //clock at 50kHz (20us tick)
	pwmSetRange(1000); //range at 1000 ticks (20ms)
    
        while(1) {
                if (v > maxValue) {
			v = minValue; 
		}			
                pwmWrite(1, v);    
                printf("V %i\n",v);
                delay(3000); 
                v += 5;  
        }
        return 0;
}
```

# Executando 

Compilando: 
```
gcc servo_pwm.c -o servo -lwiringPi  -lpthread
```

Executando: 
```
 sudo ./servo
```

# Referências

* Led RGB no Raspberry, http://www.admfactory.com/rgb-led-on-raspberry-pi-using-c/
* Pinagem do Raspberry, https://pinout.xyz/pinout/wiringpi 
* Dúvidas sobre o uso de PWM com WiringPi, https://stackoverflow.com/questions/20081286/controlling-a-servo-with-raspberry-pi-using-the-hardware-pwm-with-wiringpi
* https://projects.drogon.net/raspberry-pi/wiringpi/software-pwm-library/
* PWM com WiringPi, http://docs.biicode.com/raspberrypi/examples/wiringpi.html 
* PWM via DMA em python, http://pythonhosted.org/RPIO/pwm_py.html 
* Controlando um servo com python, http://www.toptechboy.com/raspberry-pi/raspberry-pi-lesson-28-controlling-a-servo-on-raspberry-pi-with-python/ 