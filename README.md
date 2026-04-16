# Modelagem Dinâmica de Circuitos Elétricos Lineares (RLC Série)

## Arquivos necessários
- rlc.m - Script principal com parâmetros e matrizes de espaço de estados
- rlc_simulink.slx - Modelo do Simulink com os circuitos de comparação

**ATENÇÃO:** Ambos os arquivos devem estar no mesmo diretório. O script rlc.m chama o arquivo rlc_simulink.slx automaticamente.

## O que o Simulink contém
O arquivo rlc_simulink.slx possui 3 circuitos:
1. Tensão no Resistor - compara espaço de estados com elementos de circuito
2. Tensão no Indutor - compara espaço de estados com elementos de circuito
3. Tensão no Capacitor - compara espaço de estados com elementos de circuito

## Como executar
1. Abra o MATLAB
2. Coloque os dois arquivos (rlc.m e rlc_simulink.slx) na mesma pasta
3. No Command Window, digite: rlc
4. Pressione Enter

## Resultados
O script irá executar a simulação e gerar 3 gráficos comparativos:
- Tensão no Resistor
- Tensão no Indutor
- Tensão no Capacitor

## Geração dos gráficos
Cada gráfico mostra duas curvas:
- Vermelho: Modelo em espaço de estados
- Preto: Simulação com elementos de circuito

## Parâmetros do circuito
- Resistência (R) = 1 Ω
- Indutância (L) = 10 mH
- Capacitância (C) = 10 μF
- Amplitude da fonte (Vm) = 10 V
- Frequência (f) = 60 Hz
