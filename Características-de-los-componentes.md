# Componentes del diseño electrónico

Los componentes requeridos para el el módulo de la electrónica del producto y sus respectivas características se detallan a continuación. 

---
## Microcontrolador

Fabricante: Microchip      
Modelo: PIC12F1571    
Microcontrolador de baja potencia con características: [1]
* Dispone de tres PWM de 16bits con temporizadores independientes para iluminación LED y periféricos centrales independientes. 
* Cantidad de pines: 8
* Voltaje de operación: 1,80 – 5,50 V
* Tamaño de la memoria: 1,75KB
* Tipo de memoria: Flash
* Tamaño de memoria no-volátil (SRAM): 128B
* Velocidad del CPU: 8 MIPS/DMIPS
* Corriente de operación: 30μA/MHz a 1,80V Typ.
* Modo de suspensión: 20nA a 1,80V Typ.

<img src="https://www.microchip.com/_images/products/medium/601a865f81532dea0773f35c681d1814.png" alt="drawing" width="200"/>

[detallar el tamaño del codigo, espacio en memoria utilizado]


---
## Sensor de luz

Fabricante: NTE Electronics, Inc.   
Modelo: 02-LDR1  

Fotoresistencia de orificio pasante de características: [2]
* Resistencia de cada celda según luminosidad: 50-100 kΩ a 10 lux.
* Valor mínimo de resistencia de celda según oscuridad: 5 kΩ a 25 V. 
* Longitud de onda: 540 nm. 
* Temperatura de funcionamiento: -30 a 70 °C (a temperatura ambiente).
* Voltaje máximo de operación: 100 VCC.

<img src="https://media.digikey.com/Photos/NTE-Electronics/MFG_02-LDR1.jpg" alt="drawing" width="200"/>

---
## Sensor de temperatura 

Fabricante: Texas Instruments   
Modelo: LM35DMX/NOPB  

Sensor de temperatura analógico, circuito integrado de 8 pines, de características: [3]  
* Rango de medición de temperatura local: 0 a 100 °C.
* Resolución: 10 mV/°C.
* Exactitud: ± 1.5 °C.
* Voltaje de alimentación: 4 a 30 V. 

<img src="https://media.digikey.com/Renders/Texas%20Instr%20Renders/296;4040047-3;D;8.jpg" alt="drawing" width="200"/>



---
## Interruptor pulsante 

Fabricante: NKK Switches   
Modelo: HP0215AFKP2-S   
   
Interruptor táctil pulsante, de activación superior por orificio pasante y de funcionalidad apagado-mom, es decir, si no se presiona está en estado apagado o abierto, al presionarse entra en estado de encendido; con otras características adicionales: [4]   
* Fuerza de operacion: 160gf
* Capacidad de contactos según voltaje: 3VA a 28 VCC. 
* Duración mecánica: 500 000 ciclos.  

<img src="https://media.digikey.com/Photos/NKK%20Switches%20Photos/MFG_HP0215AFKP2-S.jpg" alt="drawing" width="200"/>  

La selección de este interruptor es producto de su alta duración mecánica, lo que hace que sea un producto de larga vida útil y que no requiera de reemplazo a corto o mediano plazo, Así como su precio asequible. 

--- 
## Interruptor ON/OFF

Fabricante: Switch Components    
Modelo: RF1-1B-DC-2-B-1     

Interruptor de tecla basculante para manejo de modalidades ON/OFF del producto 
de montaje en panel a presión y de funcionalidad apagado-mom; con características adicionales: [5]
* Duración mecánica: 10 000 ciclos.
* Duración eléctrica: 6 000 ciclos. 

<img src="https://media.digikey.com/Photos/Triad-SwitchComp/MFG_RF1-1B-DC-2-B-1.jpg" alt="drawing" width="200"/>

Se seleccionó este interruptor debido a la duración mecánica y eléctrica que ofrece, siendo un producto que no requeriría de reemplazo a corto o mediano plazo; además de ser de bajo costo de adquisición. 

---
## LEDs para feedback

Fabricante: SparkFun Electronics   
Modelo: COM-16347   
LEDs RGB comerciales basados en el LED de control inteligente WS2812B de características: [6]
* Voltaje de alimentación: 3.5 a 5.3 V.
* Tiempo de retardo de transmisión: 300 ns. 
* Intensidad de iluminación para el color rojo: 390 a 420 mcd.
* Voltaje color rojo: 2.0 a 2.2 V.
* Intensidad de iluminación para el color verde: 660 a 720 mcd.
* Voltaje color verde: 3.0 a 3.4 V.
* Intensidad de iluminación para el color azul: 180 a 200 mcd.
* Voltaje color azul: 3.0 a 3.4 V.

<img src="https://media.digikey.com/Photos/Sparkfun%20Elec%20%20Photos/MFG_COM-16347.jpg" alt="drawing" width="200"/>

Este LED es un dispositivo de bajo costo, además de un bajo voltaje de conducción, baja potencia y larga vida útil, que lo convierte en un producto de bajo impacto al medio ambiente. Son LEDs útiles no sólo para el funcionamiento e iluminación de la lámpara, sino que permiten diseñar un esquema de feedback con el usuario de bajo costo, ecológico y de alto rendimiento. 


---
## Adaptador de corriente

Fabricante: KYT   
Modelo: KYT-805   

Adaptador de corriente AC-DC con voltaje de salida de 5V y corriente de salida de 1.5 a 2 A. 

<img src="https://sc04.alicdn.com/kf/H936510f307d746df9bbfa03c4fad8ca6K.jpg" alt="drawing" width="200"/>

---
### Referencias

[1] [Microchip - PIC12F1572](https://www.microchip.com/ParamChartSearch/chart.aspx?branchID=1005)    
[2] [Sensor de luz - LDR1 - Digi-Key Electronics](https://www.digikey.com/es/products/detail/nte-electronics-inc/02-LDR1/12723730)    
[3] [Sensor de temperatura - LM35DMX](https://www.digikey.es/product-detail/en/texas-instruments/LM35DMX-NOPB/LM35DMX-NOPBTR-ND/334900)    
[4] [Interruptor pulsante HP0215AFKP2-S - Digi-Key Electronics](https://www.digikey.com/es/products/detail/nkk-switches/HP0215AFKP2-S/1242036)    
[5] [Interruptor ON/OFF](https://www.digikey.com/es/products/detail/switch-components/RF1-1B-DC-2-B-1/11492841)    
[6] [LED (WS2812B) COM-16347 - Digi-Key Electronics](https://www.digikey.com/en/products/detail/sparkfun-electronics/COM-16347/11630204?utm_source=FindChips&utm_medium=buyNow)   
[7] [Placa PCB](https://jlcpcb.com/)   
[8] [Adaptador de corriente AC-DC](https://www.alibaba.com/product-detail/CB-CCC-CE-FCC-KC-Certificated_62322873700.html?spm=a2700.7724857.normal_offer.d_title.639a59a4recUpG)   
  