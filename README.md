# ACT_3_ADAN_ESCOBEDO_github_Codigo_s-filtros_digitales.
Codigo en MATLAB codigo creacion de formulas_digitales.
%% Script Principal - Actividad Filtros Digitales
clear; clc; close all;

% Parámetros generales
fs = 1000;
t = 0:1/fs:1-1/fs;

% Generar señal con tres componentes: 5Hz, 50Hz y 120Hz + Ruido
s1 = sin(2*pi*5*t);    % Baja frecuencia
s2 = sin(2*pi*50*t);   % Frecuencia media
s3 = sin(2*pi*120*t);  % Alta frecuencia
señal_sucia = s1 + s2 + s3 + 0.2*randn(size(t));

% --- EJEMPLO 1: PASA BAJOS (Para quedarnos solo con los 5Hz) ---
% Cortamos en 15Hz
pb = aplicar_filtro(señal_sucia, fs, 15, 'low');

% --- EJEMPLO 2: PASA BANDA (Para aislar los 50Hz) ---
% Rango entre 40Hz y 60Hz
p_banda = aplicar_filtro(señal_sucia, fs, [40 60], 'bandpass');

% --- Visualización Final ---
figure('Name', 'Resultados de Filtrado');
subplot(3,1,1); plot(t, señal_sucia); title('Señal Original con Ruido');
subplot(3,1,2); plot(t, pb, 'g', 'LineWidth', 1.5); title('Resultado Pasa Bajos (5Hz)');
subplot(3,1,3); plot(t, p_banda, 'r', 'LineWidth', 1.5); title('Resultado Pasa Banda (50Hz)');
