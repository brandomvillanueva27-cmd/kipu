# Kipu

**Organizador dinámico de cuentas, presupuestos y flujo de caja para negocios, técnicos independientes y proyectos en el Perú.**

Kipu es una Aplicación Web Progresiva (PWA) diseñada para reemplazar cuadernos, boletas sueltas y hojas de cálculo complejas en el celular. Permite registrar ingresos, gastos y fiados en segundos mediante texto natural o voz, controlar el saldo disponible en tiempo real y rendir cuentas por WhatsApp sin necesidad de conexión permanente a internet.

---

## Propuesta de valor

* **Adaptable al rubro en un clic:** Espacios de trabajo preconfigurados para **Comercio / Tienda**, **Servicio Técnico / Obra** y **Actividad Grupal**, con categorías y métricas ajustadas a cada actividad.
* **Registro en menos de 10 segundos:** Barra de entrada rápida tipo chat con soporte para voz (`es-PE`) y reconocimiento de múltiples ítems en una sola frase (ej. `50 cables, 30 cinta y 20 pasaje`).
* **Control preventivo de caja:** Cálculo instantáneo de saldo disponible, ingresos cobrados, gastos efectivos y cuentas por cobrar/pagar, con alertas automáticas al alcanzar el 80% y 100% del presupuesto.
* **Cierre del día y cobranza:** Resumen diario en un toque listo para compartir por WhatsApp y gestión directa de fiados pendientes.
* **Instalable y sin conexión (PWA):** Funciona desde la pantalla de inicio del teléfono como una app nativa y mantiene el registro disponible incluso sin señal móvil.

---

## Modelo de negocio (Freemium)

| Característica | Plan Gratis (S/ 0) | Plan Pro (S/ 29 / mes) |
| :--- | :---: | :---: |
| Espacios de control activos | 1 espacio | Ilimitados |
| Movimientos mensuales | Hasta 30 | Ilimitados |
| Registro rápido por texto y voz | Sí | Sí |
| Alertas de presupuesto (80% y 100%) | Sí | Sí |
| Cierre del día y gestión de fiados | Sí | Sí |
| Escáner OCR de capturas Yape/Plin y boletas | — | Sí |
| Cotizador express convertible en proyecto | — | Sí |
| Panel consolidado multi-espacio | — | Sí |
| Enlace en vivo para WhatsApp con control de privacidad | — | Sí |
| Exportación de reportes en PDF y Excel (CSV) | — | Sí |

---

## Stack tecnológico

* **Frontend:** React 18, Vite 6, Tailwind CSS 3
* **Persistencia:** Almacenamiento local (`localStorage` / preparado para `IndexedDB`)
* **Reconocimiento de voz:** Web Speech API (`es-PE` con respaldo en `es-ES`)
* **PWA:** Web App Manifest, íconos adaptativos y Service Worker generado en compilación (`dist/sw.js`)

---

## Instalación y desarrollo local

Requisitos: **Node.js 18+** y **npm 9+**.

```bash
git clone <url-del-repositorio>
cd kipu
npm install
npm run dev
```

La aplicación se ejecutará en `http://localhost:5173`.

Para probar desde un dispositivo móvil en la misma red local:

```bash
npm run dev -- --host 0.0.0.0
```

> **Nota:** El dictado por voz y la instalación como PWA requieren ejecutarse en `localhost` o bajo un despliegue seguro (`HTTPS`).

---

## Pruebas y compilación a producción

```bash
# Ejecutar pruebas unitarias
npm test

# Generar compilación de producción (incluye Service Worker)
npm run build

# Previsualizar compilación localmente
npm run preview
```

---

## Arquitectura y reglas financieras

* **Precisión monetaria:** Todos los importes se almacenan y operan internamente en céntimos enteros para evitar errores de redondeo.
* **Cálculo de caja real:** `Saldo disponible = Monto inicial + Ingresos cobrados - Gastos pagados`. Los fiados y pagos pendientes no alteran el saldo hasta confirmarse.
* **Capa de datos desacoplada:** La lógica de persistencia reside en `src/services/storage.js`, lista para escalar a sincronización en la nube.
