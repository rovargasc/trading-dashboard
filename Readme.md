# 📈 Trading Dashboard - Versión Segura

Un dashboard completo de análisis financiero con manejo seguro de API keys, listo para deployment en la nube.

## 🔒 Características de Seguridad

- ✅ **API Keys seguras**: Nunca expuestas en el código
- ✅ **Múltiples métodos de configuración**: Streamlit secrets, variables de entorno, input temporal
- ✅ **Ready para producción**: Configurado para Streamlit Cloud, Heroku, Docker, etc.
- ✅ **Archivos de protección**: .gitignore incluido

## 📊 Funcionalidades

- **Datos en tiempo real** desde Finnhub API
- **Datos históricos** desde Yahoo Finance (gratuito)
- **Análisis técnico completo**: RSI, MACD, Bollinger Bands, etc.
- **Gráficos interactivos** con Plotly
- **Recomendaciones de analistas** con tendencias históricas
- **Noticias financieras** actualizadas
- **Información de empresas** detallada

## 🚀 Deployment Options

### 1. Streamlit Cloud (Recomendado)

**Pasos:**
1. Sube tu código a GitHub (sin la API key)
2. En Streamlit Cloud:
   - Conecta tu repositorio
   - Ve a "Advanced settings" > "Secrets"
   - Agrega: `FINNHUB_API_KEY = "tu_api_key_aqui"`
3. Deploy automático

**Estructura necesaria:**
```
tu-repo/
├── trading_dashboard_secure.py
├── requirements.txt
├── .gitignore
└── .streamlit/
    └── secrets.toml  # Solo local, no subir a GitHub
```

### 2. Desarrollo Local

**Opción A: Variables de entorno**
```bash
# 1. Crear archivo .env (no subir a GitHub)
echo "FINNHUB_API_KEY=tu_api_key_aqui" > .env

# 2. Instalar python-dotenv
pip install python-dotenv

# 3. Cargar variables (agregar al inicio del script)
from dotenv import load_dotenv
load_dotenv()

# 4. Ejecutar
streamlit run trading_dashboard_secure.py
```

**Opción B: Streamlit secrets**
```bash
# 1. Crear carpeta .streamlit
mkdir .streamlit

# 2. Crear secrets.toml
echo 'FINNHUB_API_KEY = "tu_api_key_aqui"' > .streamlit/secrets.toml

# 3. Ejecutar
streamlit run trading_dashboard_secure.py
```

### 3. Heroku

**Archivos necesarios:**
```
# Procfile
web: streamlit run trading_dashboard_secure.py --server.port=$PORT --server.address=0.0.0.0

# runtime.txt
python-3.9.16
```

**Configurar variables de entorno:**
```bash
heroku config:set FINNHUB_API_KEY=tu_api_key_aqui
```

### 4. Docker

**Dockerfile:**
```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8501

CMD ["streamlit", "run", "trading_dashboard_secure.py"]
```

**Ejecutar:**
```bash
docker build -t trading-dashboard .
docker run -p 8501:8501 -e FINNHUB_API_KEY=tu_api_key_aqui trading-dashboard
```

## 📦 Instalación

### Requisitos
```bash
pip install streamlit pandas numpy plotly finnhub-python yfinance ta
```

### requirements.txt
```
streamlit>=1.28.0
pandas>=1.5.0
numpy>=1.24.0
plotly>=5.15.0
finnhub-python>=2.4.0
yfinance>=0.2.0
ta>=0.10.0
```

## 🔑 Obtener API Key de Finnhub

1. Ve a [Finnhub.io](https://finnhub.io)
2. Regístrate gratis
3. Ve a Dashboard > API Keys
4. Copia tu API key

## 🛡️ Mejores Prácticas de Seguridad

### ❌ NUNCA hagas esto:
```python
# ¡MAL! - API key expuesta
api_key = "d44bslpr01qt371ua5fg..."
```

### ✅ SÍ hagas esto:
```python
# ¡BIEN! - API key segura
api_key = st.secrets["FINNHUB_API_KEY"]  # o
api_key = os.getenv("FINNHUB_API_KEY")
```

### Archivos a proteger:
- `.env` - Variables de entorno
- `.streamlit/secrets.toml` - Secrets de Streamlit
- Cualquier archivo con API keys

### Usar .gitignore:
Incluye siempre estos archivos en `.gitignore`:
```
.env
.streamlit/secrets.toml
api_keys.txt
config.json
secrets.json
```

## 🔧 Configuración por Entorno

### Desarrollo Local
```toml
# .streamlit/secrets.toml
FINNHUB_API_KEY = "tu_api_key_de_desarrollo"
```

### Producción (Streamlit Cloud)
```
# En el panel de Streamlit Cloud > Secrets
FINNHUB_API_KEY = "tu_api_key_de_produccion"
```

### Testing
```bash
# Variable temporal (solo para testing)
export FINNHUB_API_KEY="tu_api_key_temporal"
```

## 🚨 Troubleshooting

### Error: "API Key no encontrada"
1. Verifica que el archivo `.streamlit/secrets.toml` existe
2. Verifica que la variable de entorno está configurada
3. Verifica que el nombre es exactamente `FINNHUB_API_KEY`

### Error: "You don't have access to this resource"
1. Verifica que tu API key es válida
2. Algunas funciones requieren plan de pago en Finnhub
3. El dashboard usa Yahoo Finance para históricos (gratuito)

### Error en deployment
1. Verifica que `requirements.txt` está completo
2. Verifica que las secrets están configuradas en la plataforma
3. Revisa los logs de deployment

## 📱 Uso del Dashboard

1. **Ejecutar**: `streamlit run trading_dashboard_secure.py`
2. **Seleccionar símbolos**: Usa el sidebar para elegir acciones
3. **Configurar timeframes**: Ajusta período e intervalo
4. **Analizar**: Ve gráficos, señales, noticias y recomendaciones
5. **Recomendaciones históricas**: Nueva pestaña con gráfico de barras apiladas

## 🆕 Nuevas Características

### Gráfico de Recomendaciones Históricas
- **Últimos 12 meses** de recomendaciones de analistas
- **Barras apiladas** por categoría (Strong Buy, Buy, Hold, Sell, Strong Sell)
- **Análisis de tendencias** mes a mes
- **Distribución porcentual** y cambios mensuales

## 📄 Licencia

Este proyecto es open source y está disponible bajo la licencia MIT.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:
1. Fork el proyecto
2. Crea una branch para tu feature
3. Commit tus cambios
4. Push a la branch
5. Abre un Pull Request

---

**⚠️ Importante**: Nunca subas archivos con API keys a repositorios públicos. Siempre usa los métodos seguros descritos en este README.