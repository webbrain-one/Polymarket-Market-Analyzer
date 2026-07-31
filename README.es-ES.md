

# 📊 Polymarket Advanced Analytics Toolkit

<div align="center">

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

**Un kit integral de analítica y visualización para mercados de predicción de Polymarket**

[Características](#-features) • [Instalación](#-installation) • [Uso](#-usage) • [Módulos de Analítica](#-analytics-modules) • [Ejemplos](#-examples)


<img alt="Image" src="https://raw.githubusercontent.com/abstradeapi/dumps/refs/heads/main/PolyMarket%20Analyter.png" />

</div>

---

## 🎯 Descripción General

El **Polymarket Advanced Analytics Toolkit** es una poderosa colección de scripts de análisis basados en Python que proporciona a operadores, investigadores y entusiastas de los mercados insights profundos sobre los mercados de predicción de Polymarket. 

Ya seas desarrollador o no, si buscas un control a nivel de desarrollador, este es probablemente lo que estabas buscando.
Deja de luchar con ChatGPT o Claude AI y de gastar tokens de LLM solo para corregir sus salidas o hacer que funcionen.


### ¿Por qué usar este kit?

- 🔍 **Análisis Profundo del Mercado**: Comprende la dinámica del mercado, movimientos de precios y patrones de negociación
- 📈 **Insights de Estrategia de Operador**: Analiza el comportamiento y patrones de toma de decisiones de operadores o bots individuales
- 🎨 **Visualizaciones Hermosas**: Gráficos modernos basados en gradientes con estilo profesional
- ⚡ **Datos en Tiempo Real**: Integración directa con las APIs oficiales de Polymarket
- 🧠 **Analítica Inteligente**: Cálculo automatizado de métricas clave como VWAP, momentum, volatilidad y más
- 📊 **Análisis Multidimensional**: Más de 20 tipos diferentes de visualización para una comprensión integral del mercado

<img width="1638" height="615" alt="image" src="https://github.com/user-attachments/assets/8de116e5-a196-4845-ae75-af60d1f717e0" />

---

## 🔬 Tipos de Análisis
- **Análisis de Mercado**  [ Analizar cualquier mercado ]
- **Analítica de Operaciones**   [ Analizar operaciones en un mercado específico ]
- **Análisis Específico por Operador** [ Analizar la estrategia de cualquier operador/bot específico ]

Estos 3 tipos de análisis son muy importantes si deseas construir tu propio bot o comprender a fondo la estrategia detrás de cualquier bot u operador avanzado. Nunca es tan simple como **comprar ( YES + NO < 1.0 ) o vender ( YES + NO > 1.0 ).**

> **Descifra** la estrategia con la ayuda de este kit.

**Lee más sobre los detalles del código aquí:**

[Polymarket-Market-Analyzer](https://www.notion.so/Polymarket-Market-Analyzer-2fb4b3f477798077b659efc89970ccb9)




<img width="1567" height="612" alt="image" src="https://github.com/user-attachments/assets/fe6f8cef-6972-46d9-b88f-bfc7b31f9477" />

<img width="1562" height="837" alt="image" src="https://github.com/user-attachments/assets/5991ec10-1369-4196-b62f-14d6a7b38254" />

<img width="1561" height="773" alt="image" src="https://github.com/user-attachments/assets/bdea75c7-053c-48fa-8c2f-65f3c56e0fa0" />


## 📞 Soporte

En caso de cualquier duda o problema, contáctanos aquí:

- **Problemas**: [GitHub Issues](#)
- **TG**:  t.me/dexlenai


## ✨ Features

### 🏪 Analítica a Nivel de Mercado

#### **1. Evolución de Precios y Análisis de Spread**
- Seguimiento en tiempo real de precios YES/NO con rellenos de gradiente
- Visualización de la dinámica de spread del mercado
- Agregación de series temporales (segundos/minutos)
- Detección y resaltado de volatilidad

<img width="1642" height="582" alt="image" src="https://github.com/user-attachments/assets/3f993696-918b-4bb5-ba49-0381ff21f4be" />

<img width="1648" height="475" alt="image" src="https://github.com/user-attachments/assets/ba6f1593-7a40-41db-9106-952cabe75f65" />


#### **2. Analítica de Flujo de Operaciones**
- Distribución de volumen por intervalos de tiempo
- Análisis de presión de compra vs venta
- Seguimiento de flujo de operaciones acumulado
- Correlación precio vs tamaño de operación

<img width="1640" height="575" alt="image" src="https://github.com/user-attachments/assets/e561f059-f6e3-4c86-9b76-9f62851ce7d5" />


#### **3. Visualizaciones Avanzadas de Dispersión**
- 6+ gráficos de dispersión basados en gradientes, incluyendo:
  - **Dispersión de Flujo Temporal**: Evolución de precios con gradientes basados en tiempo
  - **Línea de Tiempo Ponderada por Volumen**: Análisis multidimensional de tamaño y precio
  - **Mapas de Calor de Densidad**: Identifica clústeres clave de precio-volumen
  - **Flujo Secuencial**: Tamaños dinámicos que muestran la progresión de operaciones

<img width="1648" height="472" alt="image" src="https://github.com/user-attachments/assets/d9575d7c-d1ed-43d4-ad3a-e8f0fffb47a0" />

<img width="1645" height="467" alt="image" src="https://github.com/user-attachments/assets/d43e84c5-ccb3-4956-9f7d-807883108062" />


#### **4. Analítica Específica por Resultado**
- Seguimiento de resultados YES vs NO
- Volatilidad de precios con promedios móviles
- Análisis de velocidad de operación
- Visualización de VWAP (Precio Promedio Ponderado por Volumen)
- Distribución radial tiempo-precio


<img width="1645" height="468" alt="image" src="https://github.com/user-attachments/assets/add5dbb6-ab36-4c3a-a9ed-747292b9ac59" />


### 👤 Analítica a Nivel de Operador

#### **1. Perfilado de Estrategia**
- Análisis de puntos de entrada de posición
- Seguimiento de posición acumulada
- Desglose de ratio Compra/Venta
- Visualización de preferencia por resultados


<img width="1638" height="577" alt="image" src="https://github.com/user-attachments/assets/5d5b0178-a72a-4dbe-bb1d-6b08c88e2d6c" />



#### **2. Análisis de Ejecución**
- Temporalización y frecuencia de operaciones
- Evolución del precio de entrada
- Seguimiento del precio de entrada promedio
- Valor de posición a lo largo del tiempo

<img width="1642" height="367" alt="image" src="https://github.com/user-attachments/assets/d791da25-114e-4aa9-9e74-e74f6e51db5c" />


#### **3. Evaluación de Riesgo**
- Distribución de precio ponderada por volumen
- Estrategia de tamaño de posición
- Visualización de puntuación de riesgo
- Patrones de ajuste de operaciones

<img width="1642" height="312" alt="image" src="https://github.com/user-attachments/assets/1da73970-c4f1-4829-bdfe-ce3822763c56" />


#### **4. Insights Conductuales**
- Patrones de actividad de negociación por hora
- Correlación entre cambio de precio y cambio de tamaño
- Consistencia en el tamaño de posición
- Análisis de flujo de operaciones secuencial


<img width="1642" height="313" alt="image" src="https://github.com/user-attachments/assets/3434cc4b-104d-4294-9078-103f72f5c655" />

---

## 🚀 Installation

### Prerrequisitos
```bash
Python 3.8 o superior
Gestor de paquetes pip
```

### Instalar Dependencias

```bash
pip install requests pandas numpy matplotlib scipy
```

### Inicio Rápido

```python
import requests
import json
from datetime import datetime
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
```

---

## 📖 Usage

### Análisis Básico de Mercado

```python
# Analizar un mercado específico
market_slug = "bitcoin-up-or-down-january-29-8am-et"

# Obtener detalles del mercado
market = get_market_details_by_slug(market_slug)

# Obtener historial de precios
price_series = get_price_history(market)

# Generar análisis integral del mercado
plot_market_analyzer(market_slug)
```

### Analítica de Operaciones

```python
# Obtener operaciones del mercado
trades = get_polymarket_trades(market_id=market['conditionId'], limit=1000)

# Generar panel de analítica de operaciones
plot_trade_analytics(market_slug)

# Análisis avanzado de dispersión con gradiente
plot_gradient_scatter_analytics(market_slug)
plot_advanced_gradient_scatter(market_slug)
```

### Análisis Específico por Operador

```python
# Analizar estrategia de un operador específico
user_address = "0x6031b6e..."

# Análisis integral de estrategia del operador
plot_trader_strategy_analysis(market_slug, user_address)

# Análisis de temporalización y comportamiento del operador
plot_trader_timing_analysis(market_slug, user_address)
```

---

## 📊 Analytics Modules

### Módulo 1: Analizador de Mercado
**Propósito**: Comprender la dinámica general del mercado y el comportamiento de precios

**Visualizaciones**:
- ✅ Evolución del Precio del Mercado con Áreas de Relleno
- ✅ Dinámica de Spread del Mercado (diferencial YES-NO)

**Métricas Clave**:
- Tendencias de precios a lo largo del tiempo
- Tensión/spread del mercado
- Períodos de volatilidad

**Caso de Uso**: *Identificar puntos óptimos de entrada/salida basados en patrones históricos de precios*

---

### Módulo 2: Panel de Analítica de Operaciones
**Propósito**: Profundizar en la liquidez del mercado y la actividad de negociación

**Visualizaciones**:
- ✅ Distribución de Volumen de Operaciones a lo Largo del Tiempo (50 intervalos temporales)
- ✅ Gráfico Circular de Volumen Compra vs Venta
- ✅ Dispersión Precio vs Tamaño de Operación
- ✅ Flujo Acumulado de Operaciones (COMPRAR/VENDER)

**Métricas Clave**:
- Patrones de volumen de negociación
- Sentimiento del mercado (ratio compra/venta)
- Zonas de liquidez
- Desequilibrio en el flujo de órdenes

**Caso de Uso**: *Detectar actividad de "ballenas", manipulación de mercado o patrones de negociación inusuales*

---

### Módulo 3: Analítica de Dispersión con Gradiente
**Propósito**: Análisis multidimensional del mercado con visualizaciones avanzadas

**Visualizaciones** (6 gráficos únicos):

1. **Dispersión de Evolución Temporal**
   - Gradiente: Progresión temporal (paleta twilight)
   - Revela: Cómo cambia el comportamiento de negociación a lo largo del ciclo de vida del mercado

2. **Línea de Tiempo Ponderada por Volumen**
   - Gradiente: Intensidad de volumen (paleta plasma)
   - Revela: Cuándo ocurren operaciones grandes en relación con niveles de precio

3. **Línea de Tiempo con Gradiente Compra vs Venta**
   - Gradiente: Líneas de tiempo verdes/rojas separadas
   - Revela: Preferencias de precio específicas por lado

4. **Mapa de Calor de Densidad Precio-Tamaño**
   - Gradiente: Densidad de operaciones (paleta YlOrRd)
   - Revela: Zonas de precio-volumen más activas

5. **Línea de Tiempo vs Volumen - Gradiente de Precio**
   - Gradiente: Nivel de precio (paleta viridis)
   - Revela: Patrones de tamaño en diferentes puntos de precio

6. **Precio vs Volumen Acumulado**
   - Gradiente: Progreso acumulado (paleta coolwarm)
   - Revela: Acumulación de volumen en niveles de precio

**Caso de Uso**: *Los operadores avanzados pueden identificar liquidez oculta, niveles de soporte/resistencia y estrategias óptimas de ejecución*

---

### Módulo 4: Dispersión Avanzada con Gradiente
**Propósito**: Visualizaciones de gradiente personalizadas para reconocimiento de patrones

**Visualizaciones** (4 gráficos únicos):

1. **Dispersión Temporal con Gradiente**
   - Paleta personalizada: Gradiente púrpura-rosa-azul
   - Tamaños dinámicos de puntos y opacidad

2. **Línea de Tiempo con Multi-Gradiente**
   - Paleta personalizada: Gradiente atardecer
   - Representación de magnitud de tamaño

3. **Gradiente Ponderado por Valor**
   - Paleta personalizada: Teal-rojo-amarillo
   - Énfasis en valor de operación (precio × tamaño)

4. **Flujo Secuencial con Tamaños Dinámicos**
   - Paleta personalizada: Verde-rosa-naranja
   - Tamaños progresivos que muestran la secuencia de operaciones

**Caso de Uso**: *Los operadores de patrones pueden detectar comportamientos recurrentes y predecir movimientos futuros del mercado*

---

### Módulo 5: Analítica de Gradiente por Resultado
**Propósito**: Analizar predicciones de mercado y comportamiento específico por resultado

**Visualizaciones** (6 gráficos únicos):

1. **Línea de Tiempo por Resultado (YES vs NO)**
   - Mapas de colores de gradiente separados para resultados
   - Marcadores cuadrados para NO, círculos para YES

2. **Volatilidad de Precios con Promedio Móvil**
   - Superposición de promedio móvil de 20 períodos
   - Coloreado de gradiente basado en desviación

3. **Mapa de Velocidad de Operaciones**
   - Velocidad = Tamaño / Delta de Tiempo
   - Gradiente naranja-azul que muestra velocidad de ejecución

4. **Distribución Radial Tiempo-Precio** (Gráfico Polar)
   - Representación circular del tiempo
   - Distancia radial = nivel de precio

5. **Desequilibrio del Flujo de Órdenes**
   - Flujo acumulado COMPRAR vs VENDER
   - Progresiones de gradiente separadas

6. **Análisis VWAP**
   - Superposición del Precio Promedio Ponderado por Volumen
   - Gradiente de desviación del precio respecto al VWAP

**Métricas Clave**:
- Detección de sesgo por resultado
- Momentum de precios
- Velocidad de ejecución
- Desviación del VWAP

**Caso de Uso**: *Identificar cambios de consenso en el mercado, detectar flujo de "dinero inteligente", optimizar temporalización de ejecución*

---

### Módulo 6: Gradientes Avanzados de Distribución
**Propósito**: Análisis estadístico y patrones de distribución

**Visualizaciones** (4 gráficos únicos):

1. **Mapa de Calor de Densidad Suave**
   - Histograma 2D filtrado por Gaussiana
   - Gradiente blanco a azul marino
   - Puntos de dispersión superpuestos

2. **Distribución de Tamaño de Operación - Barras con Gradiente**
   - Histograma de 40 bins
   - Coloreado espectral con gradiente
   - Resaltado de bordes blancos

3. **Flujo de Momentum de Precio**
   - Momentum de precio de 30 períodos
   - Gradiente divergente rojo-blanco-verde
   - Muestra presión alcista/bajista

4. **Actividad de Carteras Principales**
   - Conteo de operaciones vs volumen total
   - Top 50 carteras más activas
   - Gradiente púrpura por ranking de volumen

**Caso de Uso**: *Los analistas institucionales pueden identificar carteras de "ballenas", fases de acumulación y patrones de distribución*

---

### Módulo 7: Análisis de Estrategia del Operador
**Propósito**: Perfilado integral de operadores individuales

**Visualizaciones** (9 gráficos únicos):

1. **Puntos de Entrada de Posición**
   - Dispersión separada por resultado (círculos ARRIBA, cuadrados ABAJO)
   - Gradiente de secuencia de operaciones

2. **Línea de Tiempo de Acumulación de Posición**
   - Tamaño de posición acumulada a lo largo del tiempo
   - Gradiente de progreso de púrpura a azul

3. **Gráfico Circular de Volumen Compra vs Venta**
   - Verde (COMPRAR) vs Rojo (VENDER)
   - Desglose porcentual

4. **Tamaño de Operación vs Velocidad de Ejecución**
   - Gradiente de frecuencia de operaciones
   - Paleta dorada-ámbar

5. **Evolución del Precio de Entrada & Promedio**
   - Precio de entrada promedio en ejecución
   - Gradiente cian con línea VWAP naranja

6. **Distribución de Preferencia por Resultado**
   - Gráfico de barras de operaciones ARRIBA vs ABAJO
   - Anotaciones de conteo

7. **Valor de Posición a lo Largo del Tiempo**
   - Cálculo Precio × Tamaño
   - Gradiente púrpura por intensidad de valor

8. **Distribución de Precio Ponderada por Volumen**
   - Histograma ponderado por volumen
   - Gradiente rojo-amarillo-verde

9. **Estrategia de Tamaño de Posición**
   - Cálculo de puntuación de riesgo
   - Gradiente de riesgo verde-amarillo-naranja-rojo

**Resumen Impreso**:
```
==============================================================
TRADER STRATEGY SUMMARY: ga
==============================================================
Total Trades: 47
Total Volume: 1,234.56
Average Trade Size: 26.27
Buy Trades: 35 | Sell Trades: 12
UP Positions: 28 | DOWN Positions: 19
Average Entry Price: 0.5432
Price Range: 0.04 - 0.96
==============================================================
```

**Caso de Uso**: *Comprender estrategias de competidores, aprender de operadores exitosos, identificar hacedores de mercado*

---

### Módulo 8: Análisis de Temporalización del Operador
**Propósito**: Análisis de patrones conductuales y temporales

**Visualizaciones** (4 gráficos únicos):

1. **Línea de Tiempo de Operaciones Radial** (Polar)
   - Representación circular del tiempo
   - Precio como distancia radial
   - Coloreado de gradiente por tamaño

2. **Estrategia de Ajuste de Operaciones**
   - Dispersión cambio de precio vs cambio de tamaño
   - Análisis por cuadrantes (incremento/decremento en ambos)
   - Gradiente de magnitud de cambio

3. **Consistencia en Tamaño de Posición**
   - Barras verticales que muestran operaciones individuales
   - Superposición de promedio móvil de 5 períodos
   - Gradiente verde por desviación

4. **Actividad de Negociación por Hora**
   - Histograma de 24 horas
   - Gradiente twilight (color diferente por hora)
   - Identifica ventanas de negociación activa

**Caso de Uso**: *Optimizar tu horario de negociación, comprender cuándo los mercados son más líquidos, detectar bots de negociación automatizados*

---

## 🎨 Galería de Visualizaciones

### Filosofía de Diseño
Todas las visualizaciones siguen principios de diseño modernos:
- ✨ **Fondos claros** (#f5f7fa, #f8f9fb, #fafbfc) para reducir la fatiga visual
- 🎨 **Mapas de colores de gradiente personalizados** para mejorar la percepción de datos
- ⚪ **Bordes blancos** (ancho de línea 1.5-2.5) para una separación limpia
- 📐 **Eliminación de espaldas superior/derecha** para un diseño minimalista
- 🔍 **Altos valores de alfa** (0.6-0.85) para transparencia en capas
- 📏 **Estilo profesional de cuadrícula** (alfa 0.12-0.15, líneas discontinuas)

### Paletas de Colores Utilizadas
- **Temporal**: `twilight_shifted`, `viridis`, `plasma`, `coolwarm`
- **Divergente**: Rojo-Blanco-Verde para momentum
- **Secuencial**: Gradientes púrpura, teal-naranja, verde-rosa
- **Personalizado**: Gradientes de 4 colores para insights específicos

---

## 💡 Casos de Uso

### Para Operadores Intradía
✅ Identifica puntos óptimos de entrada/salida usando la evolución de precios  
✅ Detecta soporte/resistencia con mapas de calor de densidad  
✅ Monitorea el desequilibrio del flujo de órdenes en tiempo real  
✅ Rastrea el VWAP para actividad institucional  

### Para Operadores Swing
✅ Analiza patrones de volumen acumulado  
✅ Identifica zonas de acumulación de "ballenas"  
✅ Estudia cambios en la preferencia de resultados a lo largo de los días  
✅ Rastrea cambios de momentum con promedios móviles  

### Para Hacedores de Mercado
✅ Comprende la dinámica del spread  
✅ Identifica brechas de liquidez  
✅ Optimiza la colocación de cotizaciones usando la distribución de tamaño de operación  
✅ Detecta selección adversa con análisis de velocidad  

### Para Investigadores
✅ Estudia la eficiencia de los mercados de predicción  
✅ Analiza patrones de comportamiento de operadores  
✅ Identifica manipulación de mercado  
✅ Compara efectividad de estrategias entre operadores  

### Para Gestores de Cartera
✅ Rastrea actividad de carteras principales  
✅ Monitorea concentración de posiciones  
✅ Evalúa sentimiento del mercado (ratios compra/venta)  
✅ Evalúa exposición al riesgo con análisis de tamaño de posición  

---

## 📈 Ejemplo de Salida

### Resumen de Análisis de Mercado
```python
Market: Bitcoin Up or Down - January 29, 8AM ET
Condition ID: 0x241b8e1b706543d725c6e7bff4...
Total Trades: 1,000
Time Range: 1,440 minutes (24 hours)
Price Range: 0.02 - 0.98
Spread Range: 0.01 - 0.15
```

### Resumen de Análisis del Operador
```python
Trader: ga
Total Trades: 47
Total Volume: 1,234.56
Win Rate: 68.1% (based on outcome)
Favorite Outcome: UP (59.6%)
Most Active Hour: 14:00 UTC
Average Position Hold: 2.3 hours
```

---

## 🔧 Referencia de la API

### Funciones Principales

#### `get_market_details_by_slug(market_slug: str) -> dict`
Obtiene información completa del mercado, incluyendo tokens, timestamps y metadatos.

**Parámetros**:
- `market_slug`: Identificador de mercado optimizado para URL

**Retorna**: Diccionario con detalles del mercado incluyendo `conditionId`, `clobTokenIds`, `start_ts`, `end_ts`

---

#### `get_price_history(market_info: dict) -> list`
Recupera datos históricos de precios para resultados YES/NO.

**Parámetros**:
- `market_info`: Diccionario de mercado desde `get_market_details_by_slug()`

**Retorna**: Lista de tuplas `[(yes_price, no_price), ...]` como porcentajes enteros

---

#### `get_polymarket_trades(market_id: str, user_address: str = None, limit: int = 1000) -> list`
Obtiene historial de operaciones para un mercado o usuario específico.

**Parámetros**:
- `market_id`: Condition ID del mercado
- `user_address`: (Opcional) Dirección Ethereum del operador
- `limit`: Máximo de operaciones a obtener (predeterminado 1000)

**Retorna**: Lista de diccionarios de operaciones

---

### Funciones de Visualización

#### Nivel de Mercado
- `plot_market_analyzer(market_slug)` - 2 gráficos
- `plot_trade_analytics(market_slug)` - 4 gráficos
- `plot_gradient_scatter_analytics(market_slug)` - 6 gráficos
- `plot_advanced_gradient_scatter(market_slug)` - 4 gráficos
- `plot_outcome_gradient_analytics(market_slug)` - 6 gráficos
- `plot_advanced_distribution_gradients(market_slug)` - 4 gráficos

#### Nivel de Operador
- `plot_trader_strategy_analysis(market_slug, user_address)` - 9 gráficos + resumen
- `plot_trader_timing_analysis(market_slug, user_address)` - 4 gráficos

**Total**: 35+ visualizaciones únicas

---

## 🛠️ Configuración Avanzada

### Personalizar Agregación de Tiempo

```python
# Predeterminado: 60 puntos por minuto
points_per_minute = 60

# Para análisis de alta frecuencia
points_per_minute = 120

# Para análisis de baja frecuencia
points_per_minute = 30
```

### Ajustar Paletas de Gradiente

```python
from matplotlib.colors import LinearSegmentedColormap

# Crear gradiente personalizado
custom_cmap = LinearSegmentedColormap.from_list(
    'my_gradient', 
    ['#start_color', '#mid_color', '#end_color']
)
```

### Filtrar Operaciones

```python
# Filtrar por tamaño mínimo
df_filtered = df[df['size'] >= 10]

# Filtrar por rango de tiempo
df_recent = df[df['timestamp'] > '2024-01-28']

# Filtrar por resultado
df_yes = df[df['outcome'] == 'Yes']
```

---

## 📚 Diccionario de Datos

### Objeto de Mercado
```python
{
    'slug': 'market-slug',
    'conditionId': '0x...',
    'clobTokenIds': ['token1', 'token2'],
    'start_ts': 1234567890,
    'end_ts': 1234567890,
    'start_time_iso': '2024-01-29T08:00:00Z',
    'end_time_iso': '2024-01-29T16:00:00Z'
}
```

### Objeto de Operación
```python
{
    'proxyWallet': '0x...',
    'side': 'BUY' | 'SELL',
    'asset': 'token_id',
    'conditionId': '0x...',
    'size': 26.0,
    'price': 0.96,
    'timestamp': 1769694808,
    'outcome': 'Up' | 'Down',
    'outcomeIndex': 0 | 1,
    'name': 'trader_username',
    'pseudonym': 'Ga',
    'transactionHash': '0x...'
}
```

---

## 🚦 Mejores Prácticas

### Optimización de Rendimiento
1. **Limitar la obtención de operaciones** a la cantidad necesaria (500-1000 para la mayoría de los análisis)
2. **Almacenar en caché los datos del mercado** para evitar llamadas repetidas a la API
3. **Usar filtrado por tiempo** para análisis de mercados recientes
4. **Agreguar datos** antes de graficar para conjuntos de datos grandes

### Flujo de Trabajo de Análisis
1. Comienza con una **visión general a nivel de mercado** (`plot_market_analyzer`)
2. Profundiza en los **patrones de operaciones** (`plot_trade_analytics`)
3. Identifica a los **operadores clave** a partir de datos de volumen
4. Analiza **estrategias individuales** (`plot_trader_strategy_analysis`)
5. Compara **patrones de temporalización** entre operadores exitosos

### Consejos de Interpretación
- **Spread alto** = Baja liquidez o alta incertidumbre
- **Densidad agrupada** = Soporte/resistencia fuerte
- **Desviación del VWAP** = Oportunidad potencial de reveración a la media
- **Desequilibrio del flujo de órdenes** = Sesgo direccional
- **Picos de velocidad** = Eventos informativos o manipulación

---


## ⚠️ Descargo de Responsabilidad

Este kit es únicamente para **fines educativos y de investigación**. 

- No es asesoramiento financiero
- No hay garantías de precisión ni rentabilidad
- Úsalo bajo tu propio riesgo
- Realiza siempre tu propia investigación (DYOR)
- El rendimiento pasado no indica resultados futuros

La negociación en Polymarket conlleva riesgos. Opera solo con fondos que puedas permitirte perder.

--- 

<div align="center">

**Hecho con ❤️ para la comunidad de Polymarket**

⭐ ¡Dale una estrella a este repositorio si lo encuentras útil!

</div>
