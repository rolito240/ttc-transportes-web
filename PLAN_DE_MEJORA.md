# PLAN DE MEJORA — TTC Transportes Terrestres de Carga

## Estado actual del sitio

Sitio Next.js desplegado en Vercel con:
- Hero section y branding
- Indicadores clave operativos
- Portafolio de servicios (carga seca, líquida, extradimensionada, contenerizada)
- Centro de control con trazabilidad satelital
- Catálogo técnico de unidades
- Mapa de cobertura nacional
- Formulario B2B
- Footer con datos de contacto

---

## 1. CHATBOT IA (Prioridad: ALTA)

Integrar chatbot con IA entrenado con información de TTC.

**Funcionalidades:**
- Responder preguntas sobre servicios y tarifas
- Capturar leads automáticamente (nombre, teléfono, servicio)
- Cotizaciones rápidas por tipo de carga
- Derivar a asesor humano cuando sea necesario
- Integración con WhatsApp Business API

**Stack sugerido:** Reutilizar la misma arquitectura del chatbot del colegio (el que ya está funcionando).

---

## 2. FORMULARIO B2B INTELIGENTE (Prioridad: ALTA)

- Formulario multi-paso: tipo de carga, origen, destino, volumen, fechas
- Cotización automática parametrizada
- Adjuntar documentos (guías, fotos)
- Notificación al área comercial por email + WhatsApp
- Confirmación con número de radicado
- Integración CRM

---

## 3. SISTEMA DE TRACKING EN VIVO (Prioridad: MEDIA)

Reemplazar "Consulta de tracking en construcción" por un sistema funcional:
1. MVP con datos mock para demostración
2. Integración real con API GPS (Wialon, Traccar)
3. Dashboard de operaciones con alertas por geocerca

---

## 4. SEO Y RENDIMIENTO (Prioridad: ALTA)

- Schema markup `TransportationCompany` y `LogisticsService`
- Meta descriptions únicas por sección
- Google Business Profile vinculado
- Sitemap.xml optimizado
- WebP en lugar de JPEG
- Lighthouse target: 90+

---

## 5. MEJORAS VISUALES (Prioridad: MEDIA)

- Video background en hero
- Animaciones scroll-reveal
- Timeline interactivo "Historia TTC"
- Galería de flota con filtros
- Testimonios de clientes
- Mapa de cobertura interactivo

---

## 6. CORREOS MICROSOFT 365 (Migración)

**50 buzones** de GoDaddy a Microsoft 365.

| Concepto | Precio COP |
|----------|-----------|
| Microsoft 365 Business Basic (50 usuarios/mes) | ~$600,000/mes |
| Honorarios migración (una vez) | $2,500,000 - $5,000,000 |
| Configuración DNS/DKIM/DMARC | $300,000 - $500,000 |

**Proceso:**
1. Contratar Microsoft 365 Business Basic o Standard
2. Configurar dominio en Microsoft 365
3. Migrar buzones con herramienta nativa
4. Configurar DNS y seguridad de correo
5. Capacitar usuarios

---

## Cómo pushear tu código local

```bash
cd ruta/del/proyecto/ttc
git remote add origin https://github.com/rolito240/ttc-transportes-web.git
git branch -M main
git push -u origin main
```

Luego en Vercel: Importar repositorio `rolito240/ttc-transportes-web` y conectar.
