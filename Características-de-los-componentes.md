# Componentes del diseño electrónico

Los componentes requeridos para el el módulo de la electrónica del producto y sus respectivas características se detallan a continuación. 

## Microcontrolador

Fabricante: Microchip   
Modelo: PIC12F1572   

Microcontrolador de baja potencia con características: [1]
* Dispone de tres PWM de 16bits con temporizadores independientes para iluminación LED y periféricos centrales independientes. 
* Cantidad de pines: 8
* 4 canales de 10bits ADC con voltaje de referencia.
* Conversor analógico-digital de 5bits. 
* Voltaje de operación: 1,80 – 5,50 V
* Tamaño de la memoria programable: 3,5KB
* Tipo de memoria: Flash
* Memoria SRAM: 256B
* Velocidad del CPU: 8 MIPS/DMIPS
* Corriente de operación: 30μA/MHz a 1,80V Typ.
* Modo de suspensión: 20nA a 1,80V Typ.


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



---
## Sensor de temperatura 

Fabricante: Texas Instruments   
Modelo: LM35DMX/NOPB  

Sensor de temperatura analógico, circuito integrado de 8 pines, de características: [3]  
* Rango de medición de temperatura local: 0 a 100 °C.
* Resolución: 10 mV/°C.
* Exactitud: ± 1.5 °C.
* Voltaje de alimentación: 4 a 30 V. 



---
## Interruptor pulsante 

Fabricante: NKK Switches   
Modelo: HP0215AFKP2-S   
   
Interruptor táctil pulsante, de activación superior por orificio pasante y de funcionalidad apagado-mom, es decir, si no se presiona está en estado apagado o abierto, al presionarse entra en estado de encendido; con otras características adicionales: [4]   
* Fuerza de operacion: 160gf
* Capacidad de contactos según voltaje: 3VA a 28 VCC. 
* Duración mecánica: 500.000 ciclos.    

[justificar duracion mec vs costo]


--- 
## Interruptor ON/OFF

Fabricante: Switch Components    
Modelo: RF1-1B-DC-2-B-1     

Interruptor de tecla basculante para manejo de modalidades ON/OFF del producto 
de montaje en panel a presión y de funcionalidad apagado-mom; con características adicionales: [5]
* Duración mecánica: 10.000 ciclos.
* Duración eléctrica: 6.000 ciclos. 





--
### Referencias

[1] [Microchip - PIC12F1572](https://www.microchip.com/ParamChartSearch/chart.aspx?branchID=1005)    
[2] [Sensor de luz - LDR1 - Digi-Key Electronics](https://www.digikey.com/es/products/detail/nte-electronics-inc/02-LDR1/12723730)    
[3] [Sensor de temperatura - LM35DMX](https://www.digikey.es/product-detail/en/texas-instruments/LM35DMX-NOPB/LM35DMX-NOPBTR-ND/334900)    
[4] [Interruptor pulsante HP0215AFKP2-S - Digi-Key Electronics](https://www.digikey.com/es/products/detail/nkk-switches/HP0215AFKP2-S/1242036)    
[5] [Interruptor ON/OFF](https://www.digikey.com/es/products/detail/switch-components/RF1-1B-DC-2-B-1/11492841)    
[6] [LED (WS2812B) COM-16347 - Digi-Key Electronics](https://www.digikey.com/en/products/detail/sparkfun-electronics/COM-16347/11630204?utm_source=FindChips&utm_medium=buyNow)   
[7] [Placa PCB](https://jlcpcb.com/)   
[8] [Adaptador de corriente AC-DC](https://www.alibaba.com/product-detail/CB-CCC-CE-FCC-KC-Certificated_62322873700.html?spm=a2700.7724857.normal_offer.d_title.639a59a4recUpG)   
[9] [Resisitencia RNF14FTD280R - Digi-Key Electronics](https://www.digikey.com/es/products/detail/stackpole-electronics-inc/RNF14FTD280R/1682149)   
[10] [Resistencia CF14JT10K0 - Digi-Key Electronics](https://www.digikey.com/es/products/detail/stackpole-electronics-inc/CF14JT10K0/1741265)  