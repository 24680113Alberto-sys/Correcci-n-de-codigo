Sistema de Punto de Venta multiplataforma desarrollado con el framework **Flet** (Python). Permite gestionar ventas, gastos, inventario y visualizar analíticas en tiempo real. Este repositorio documenta la versión estable tras la corrección de **6 errores críticos** identificados durante la fase de pruebas.

---

##  Tabla de Contenidos

- [Características](#-características)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Requisitos](#-requisitos)
- [Instalación y Ejecución](#-instalación-y-ejecución)
- [Módulos del Sistema](#-módulos-del-sistema)
- [Corrección de Errores](#-corrección-de-errores)
- [Autor](#-autor)

---

##  Características

| Módulo | Descripción |
|---|---|
|  **Punto de Venta** | Gestión de carrito, registro de ventas y control de inventario |
|  **Gastos** | Registro y categorización de egresos diarios |
|  **Dashboard** | KPIs en tiempo real: ventas, gastos, ganancia neta y gráficas |
|  **Historial** | Consulta de transacciones del día en formato tabla |
|  **Cierre de Día** | Generación de resumen financiero diario en JSON |

---

## 📁 Estructura del Proyecto

```
POS-Flet/
│
├── main.py                  # Punto de entrada, navegación y layout principal
│
├── core/
│   ├── __init__.py
│   └── data_manager.py      # Capa de acceso a datos (DAL) — JSON persistence
│
├── views/
│   ├── __init__.py
│   ├── pos_view.py          # Vista de ventas y carrito
│   ├── gastos_view.py       # Vista de registro de gastos
│   ├── dashboard_view.py    # Vista de analíticas y KPIs
│   ├── historial_view.py    # Vista de historial de transacciones
│   └── cierre_dia_view.py   # Vista de cierre diario
│
├── data/                    # Persistencia local (archivos JSON, generados en runtime)
│   ├── ventas.json
│   ├── gastos.json
│   ├── inventario.json
│   └── cierres/
│
├── docs/
│   └── BUGFIX_REPORT.md     # Reporte detallado de corrección de errores
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

##  Requisitos

- Python **3.10** o superior
- Flet

```bash
pip install flet
```

---

##  Instalación y Ejecución

```bash
# 1. Clona el repositorio
git clone https://github.com/tu-usuario/POS-Flet.git
cd POS-Flet

# 2. Instala las dependencias
pip install -r requirements.txt

# 3. Ejecuta la aplicación
python main.py
```

> La aplicación también es compatible con despliegue en **Android/iOS** a través de `flet build apk`.

---

##  Módulos del Sistema

### `core/data_manager.py`
Clase `DataManager` — gestiona toda la persistencia en archivos JSON locales. Detecta automáticamente si se ejecuta en un entorno móvil (`FLET_APP_STORAGE`) o de escritorio.

**Métodos principales:**
- `registrar_venta(carrito, total)` — guarda la venta y descuenta el inventario
- `registrar_gasto(concepto, monto)` — registra un egreso
- `get_kpis_y_graficos()` — retorna datos para el dashboard
- `cerrar_dia()` — genera el resumen financiero del día
- `deshacer_ultima_venta()` — revierte la última transacción

### `views/`
Cada vista hereda de `ft.Container` y recibe `page` y `data_manager` como dependencias. La navegación se gestiona desde `main.py` mediante `ft.NavigationRail`.

---

##  Corrección de Errores

Se identificaron y corrigieron **6 bugs intencionales** distribuidos en 3 módulos. A continuación, un resumen ejecutivo:

| # | Módulo | Tipo de Error | Estado |
|---|---|---|---|
| 1 | `gastos_view.py` | Tipo de dato incorrecto (str → float) | ✅ Corregido |
| 2 | `gastos_view.py` | Evento `on_click` desconectado | ✅ Corregido |
| 3 | `dashboard_view.py` | Falta de `page.update()` al cargar datos | ✅ Corregido |
| 4 | `dashboard_view.py` | Fórmula de balance invertida | ✅ Corregido |
| 5 | `historial_view.py` | Referencia de atributo incorrecta (self) | ✅ Corregido |
| 6 | `historial_view.py` | Índice incorrecto al mapear filas de tabla | ✅ Corregido |



