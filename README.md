# ACT_3_ADAN_ESCOBEDO_github_Codigo_s-filtros_digitales.
Codigo en MATLAB codigo creacion de filtros de señal de ruido.
% Frecuencia de muestreo
fs = 1000; 
t = 0:1/fs:1;

% Señal compuesta (dos frecuencias)
senal = sin(2*pi*5*t) + sin(2*pi*50*t);

% Ruido blanco
ruido = 0.5*randn(size(t));

% Señal con ruido
senal_ruidosa = senal + ruido;

% Graficar señal con ruido
figure
plot(t, senal_ruidosa)
title('Señal con Ruido')
xlabel('Tiempo')
ylabel('Amplitud')
