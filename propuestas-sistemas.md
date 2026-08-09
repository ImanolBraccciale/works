# Propuestas de Sistemas — APEX · El Fortín · Enrico

> **Documento de ingeniería comercial.** Cada propuesta parte del "deseado" (sin limitaciones) y se baja a fases priorizadas por impacto. Marqué 🔌 cuando necesita integración externa (pasarela de pago, WhatsApp, ERP, FISCAL etc.) y 🧩 cuando es 100% desarrollo propio. Ticket orientativo en USD.

---

# A) METALÚRGICA EL FORTÍN SRL — "la fábrica que vende sin vidriera"

## Diagnóstico de oportunidad
Cero web funcional (solo un BlogSpot de 2010). Vende silos, galpones, tinglados, casillas rodantes petroleras y acoplados a todo el país. Su producto se cotiza **por medidas y especificaciones** → perfecto para un cotizador paramétrico. Cliente final: agro + petróleo (Vaca Muerta).

## 1. Plataforma "fábrica visible" (Fase 1 — MVP)
- **Web corporativa premium:** catálogo de productos (silos base aérea/subterránea, extractores, elevadores chimango, galpones, tinglados, tanques cisterna, acoplados, casillas rodantes rurales y petroleras).
- 🧩 **Fichas técnicas descargables** (PDF generado al instante por producto).
- **Galería de obras instaladas** (fotos reales en Vaca Muerta, Neuquén, Chubut) → prueba social de 40 años.
- **Formulario de consulta → WhatsApp:** cada botón abre conversación con datos precargados (producto + medidas) 🧩+🔌.
- **SEO local y nacional:** "fábrica de silos La Pampa", "casillas petroleras Vaca Muerta", "galpones tinglados Neuquén".

**Ticket:** US$4.000–6.000

## 2. Cotizador paramétrico online (Fase 2 — diferenciador)
- El prospecto elige: tipo de producto (silo galpón casilla acoplado) → ingresa **medidas (ancho/largo/alto/cap. toneladas)** → el sistema calcula automáticamente una **cotización con rangos de precio**.
- Reglas = las que usa Solaro hoy (tablas internas de precio por m² / por tonelada). Nos sentamos 1 mañana y las cargamos.
- El cotizador genera: PDF de propuesta con su logo + **guardado de cotizaciones y seguimiento** (estado: enviada/vista/aceptada).
- 🧩 Panel simple: Solaro o un administrativo **edita precios y catálogo sin programar**.
- 🔌 Opción: integrarse a WhatsApp Business API para reenviar la cotización al cliente.

**Ticket:** US$8.000–12.000 (junto con Fase 1)

## 3. Portal de clientes / seguimiento de obra (Fase 3)
- Cliente con número de orden puede ver **estado de su obra** (en producción, en soldadura, lista, en transporte) con fotos por etapa.
- **Historial de compras y re-compras** (repuestos, extensión de galpón).
- Comunica profesionalismo a operadoras y acopiadores que hoy llaman por teléfono a ver cómo viene su silo.

**Ticket:** US$4.000–6.000 acumulativo

## 4. Extras sugeridos (según apetito)
- **Inventario de repuestos digital** + pedido online.
- **Portal de mantenimiento preventivo** para silos instalados (recordatorios de inspección a los 2/5 años).
- **Banner de "empleo":** Solaro está desesperado por soldadores/matriceros → sección de reclutamiento robusta con formulario de CV (le resuelve un dolor real y deja de pagar avisos).

**Total "full" estimado:** US$14.000–22.000 + mantenimiento mensual US$150–300.

---

# B) APEX METALÚRGICA S.A. — "el exportador con la web en riesgo"

## Diagnóstico de oportunidad
Ya tiene marca fuerte, exporta a Brasil (vía Apolo → Petrobras), provee a YPF, y tiene WP desactualizado/expuesto. Su cliente es B2B técnico: necesita **portal de catálogo técnico con trazabilidad y certificados**, no un folleto.

## 1. Puesta en nivel de seguridad + imagen (Fase 0 — obligatorio para vender el resto)
- Auditoría autorizada (con acuerdo por escrito) + **hardening**: CSP real, desactivar/restringir XML-RPC y REST expuesta, actualizar WP/plugins/tema, WAF/CDN, 2FA en panel.
- Decisión estratégica: **endurecer el WP actual** (más barato) vs **replataformar** a algo moderno (mejor a mediano plazo).
- 🧩 Cabeceras de seguridad, backup automatizado, monitoreo de disponibilidad.

**Ticket:** US$1.500–3.500 (auditoría + hardening) — sirve de "puerta de entrada" ETHICA y demostrable.

## 2. Catálogo técnico B2B interactivo (Fase 1)
- Catálogo de productos por **grado de varilla** (DA78, DSK90, DSX75 nuevo), con **fichas interactivas**: propiedades mecánicas + químicas (según API 11B), código de colores, disponibilidad de diámetros.
- **Visualizador de sección:** modelos 3D simples de varillas/cuplas con medidas (🧩).
- **Buscador por aplicación** ("fluidos corrosivos" → DSX75).
- **Certificados descargables** por producto 🧩.
- **Multi-idioma ES / EN / PT-BR** (ya tienen links BR/EN rotos → aprovechar).

**Ticket:** US$5.000–9.000

## 3. Portal B2B con trazabilidad por lote (Fase 2 — diferenciador único del país)
- Cada entrega a YPF/Apolo/Petrobras registra **lote → certificado de material (mill/test) → rastreo API 11B**.
- Cliente (operadora o integrador) ingresa a zona privada: ve **historial de pedidos, lotes entregados, certificados descargables, estado de producción**.
- 🔌 Integración con su ERP/planilla de producción actual (Excel o sistema interno) para volcar lotes automáticamente.
- **Deal registration / cotizaciones:** el equipo comercial (Iglesias) sube ofertas y el cliente las acepta online.

**Ticket:** US$10.000–15.000 acumulativo

## 4. Sistema comercial + prescripción (Fase 3)
- **Calculadora técnica de selección de varilla** (reviste propuesta médica al rubro): según profundidad de pozo, carga, fluido → sugiere grado y diámetro 🧩 (reglas públicas API + las propias de APEX).
- **CRM petrolero:** seguimiento de oportunidades (YPF, operadoras de Neuquén, Apolo en Brasil), calendarización de visitas, alertas de recompra por desgaste.
- 🔌 Integración con WhatsApp/LinkedIn para captación de leads de ferias (Bahia Oil&Gas).

**Total "full" estimado:** US$20.000–30.000 + mantenimiento/vigilancia US$250–500/mes.

---

# C) ENRICO S.A. — "la marca pampeana que compite con Bimbo"

## Diagnóstico de oportunidad
Única fábrica de pan lactal de La Pampa. Marca con identidad local fuerte (22 empleados, 4 panaderías propias, distribución a supermercados en ~6 localidades). Web = 1 imagen. Vende B2B (supermercados) y B2C (consumidor final en sus tiendas).

## 1. Web de marca + contenido (Fase 1 — rápida y visible)
- **Rediseño completo:** historia familiar ("de La Norteña a Enrico"), proceso de producción (fotos de la fábrica — a Darío le encanta mostrar), línea de productos con **fotos profesionales**.
- 🧩 **Catálogo con info nutricional y alérgenos** (cumpliendo normativa argentina de etiquetado frontal — valor real para el rubro).
- **Dónde comprar:** mapa con los supermercados que los venden (La Anónima, Chango Más, Cooperativa Obrera) + sus 4 tiendas propias 🧩🗺️.
- **Recetas + blog:** contenido SEO "pan lactal", "masas", "prepizzas" → atrae al consumidor que decide góndola.
- **Sistema de pedidos WhatsApp** para consumidores de Santa Rosa 🧩+🔌.

**Ticket:** US$3.000–5.000

## 2. E-commerce y pedidos B2B (Fase 2)
- **Catálogo B2B para supermercados/retail:** carrito con **mínimos y crédito** (comercios piden online grandes cantidades; hoy lo hacen por teléfono).
- 🔌 Pasarela (MercadoPago / transferencia) + **facturación** según su sistema actual.
- **E-commerce B2C** para venta directa a hogares de Santa Rosa/Toay (repostería premium, prepizzas, pan para eventos) con entregas programadas.
- **Suscripciones recurrentes** ("pan fresco todos los sábados") — modelo increíblemente rentable para una panificadora 🧩.

**Ticket:** US$6.000–10.000 acumulativo

## 3. Gestión integrada fábrica ↔ 4 panaderías (Fase 3)
- 🔌 **Control de inventario y trasnferencias:** lo que sale de la fábrica a cada tienda, merma, devoluciones.
- **POS (punto de venta)** en las 4 tiendas propias sincronizado con stock central (o integración con el POS que ya use) 🔌.
- **Programación de las 5 rutas de distribución** (Darío) con órdenes de despacho digitales.
- **Dashboard:** ventas por canal (supermercados / tiendas propias / web), producto más vendido (ya saben que es lactal chico y el integral con semillas).

**Total "full" estimado:** US$12.000–18.000 + mantenimiento US$150–300/mes.

---

# RESUMEN Y PRIORIZACIÓN

| Empresa | Fase 1 (rápida) | Full | Ruta sugerida |
|---|---|---|---|
| **El Fortín** | US$4.000–6.000 | US$14.000–22.000 | Fase 1 web + Fase 2 cotizador = el "blow up" de ticket |
| **APEX** | US$1.500–3.500 (seguridad) | US$20.000–30.000 | Entrar por auditoría autorizada → catálogo → portal lotes |
| **Enrico** | US$3.000–5.000 | US$12.000–18.000 | Entrar por rediseño rápido → pedidos B2B → gestión tiendas |

**Secuencia estratégica recomendada:**
1. **APEX:** la auditoría autorizada es la **puerta ética y técnica** al ticket más alto (US$20-30k). Muestra seriedad y genera el "primer sí" fácil.
2. **El Fortín:** vender Fase 1 + **cotizador** juntos (US$12k+). Es el cliente con dolor más puro (cero digital) y decisor único (Solaro).
3. **Enrico:** rediseño rápido de menor esfuerzo para ganar un cliente de marca y referencias locales; luego escalar a pedidos B2B.

> 🤷♂️ Marco con ⚠️ todo lo que requiere integración con sistemas que ellos ya usan (facturación, POS, ERP). En la visita inicial conviene preguntar **qué software usan hoy** para facturar/gestionar stock — después se decide si integramos (🔌) o si el sistema vive independiente (🧩) con carga manual de datos.