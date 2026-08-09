# Informe Técnico — Auditoría superficial (pasiva) apex.com.ar

> **Documento de inteligencia competitiva para venta.** Intervenciones realizadas: solicitudes HTTP públicas normales (GET), lectura de cabeceras y HTML público. **No se ejecutaron exploits, ni accesos no autorizados, ni pruebas activas de intrusión.**
> Un análisis *activo* de vulnerabilidades sobre un dominio ajeno requiere **autorización por escrito del titular** (responsable legal en ARG: Ley 26.388). Este informe documenta lo visible públicamente como insumo para proponer una auditoría autorizada pagada.

---

## 1. Datos técnicos públicos recolectados (verificables)

| Elemento | Valor detectado |
|---|---|
| Plataforma | **WordPress** (meta generator: `WordPress 7.0.3`) |
| Dominio | apex.com.ar |
| Constructor de páginas | **Elementor 4.2.2** |
| Tema | Hello Elementor 3.3.0 |
| Plugins visibles | Header-Footer Elementor 2.9.2, Sticky Header 2.2.0, Premium Addons 4.11.96, Essential Addons 6.7.2, Cookie-… |
| Backend | **PHP/8.2.32 expuesto** vía cabecera `X-Powered-By` |
| API REST | **Expuesta** (`wp-json/` pública) |
| XML-RPC | **Habilitado** (referencia `xmlrpc.php?rsd`) |
| Cabeceras | `Server: hidden` (ok) · X-Frame-Options, X-Content-Type-Options, X-XSS-Protection, Referrer-Policy presentes |
| CSP | Presente pero solo `upgrade-insecure-requests` (muy débil) |
| robots | `noindex, nofollow` global en home |

---

## 2. Observaciones de riesgo (superficie visible)

### 2.1 Información sensible expuesta públicamente
- La meta tag `generator` **expone el número exacto de versión de WordPress** → un atacante consulta bases públicas (CVE/WPScan) de fallas para esa versión sin esfuerzo.
- La cabecera **`X-Powered-By: PHP/8.2.32`** revela el runtime → targeting por CVEs de PHP.
- Versiones exactas de **Elementor, tema y plugins** visibles en URLs de CSS/JS (`?ver=`).

### 2.2 API REST y XML-RPC abiertos
- **REST API (`/wp-json/`):** en muchas instalaciones permite **enumerar usuarios** y acceder a metadatos de contenido. Vector típico de fuerza bruta dirigida.
- **XML-RPC (`xmlrpc.php`):** vector de **ataques de amplificación (pingback)** y de **fuerza bruta con un solo POST (system.multicall)**, además de superficie de ataque histórica por CVEs.

### 2.3 Extensión de plugins (superficie de ataque alta)
- Con **Elementor + 4+ plugins de terceros**, cada plugin agrega vectores propios. Los plugins de "addons" suelen tener historial de CVEs. Desactualizaciones se detectan por el `?ver=` a simple vista.

### 2.4 Fallas de hardening
- **CSP insuficiente:** solo `upgrade-insecure-requests`. No restringe fuentes de scripts (XSS), ni `object-src`, ni reporta.
- No se observa **cabecera de `Permissions-Policy`** ni cookie con `__Host-` / flags fuertes (verificar en auditoría autorizada).

---

## 3. Impacto comercial para la venta

Una web corporativa de **proveedor petrolero** (YPF, Petrobras, GAPP) que se ve vulnerable **compromete la confianza B2B y el cumplimiento del cliente**:

- Clientes (operadoras) auditan a proveedores; un dominio "a medias" o desactualizado **refleja mal en el procurement**.
- Cualquier incidente (defacement, malware, credenciales) **ensucia el brand trust petróleo** que tanto cuidaron en LinkedIn/YPF.
- El orgullo de la empresa ("mejor producto, tecnología Norris") no se refleja en su superficie digital.

---

## 4. Propuesta que resolvería sus necesidades (además de la web)

| Necesidad | Solución a vender | Ticket parcial |
|---|---|---|
| Seguridad del sitio actual | Auditoría autorizada + hardening (CSP real, desactivar XML-RPC, restringir REST, actualizar WP/plugins, WAF/CDN, 2FA) | US$1.500–3.000 |
| Imagen de proveedor petrolero | Rediseño/platforma B2B (sin CMS obsoleto) | US$5.000–10.000 |
| Negocio internacional | Portal en PT/EN + catálogo técnico + certificados descargables | incluido/adicional |
| Continuidad | Mantenimiento mensual (hardening + backups + monitoreo) | US$200–400/mes |

**Pitch de entrada (a Miguel Iglesias o Arturo Acevedo):**
> "Como proveedor de YPF y Petrobras, la ficha de seguridad de su dominio es parte del expediente que las operadoras revisan. Hoy el sitio expone públicamente su versión de WordPress, su PHP y su API sin protección. Con su autorización le hago una auditoría breve y le entrego un plan de endurecimiento —y luego vemos si conviene llevar la plataforma al nivel de la marca."

---

## 5. Nota legal/ética

- Lo documentado aquí proviene de **lectura pública normal de una página web** y cabeceras (información ya accesible a cualquier visitante).
- **No** se debe: probar credenciales, usar exploits, escanear con herramientas agresivas (WPScan activo, nmap completo), ni intentar acceso al panel, **sin autorización escrita del dominio**.
- El camino correcto para profundizar: firmar **acuerdo de auditoría (pentest autorizado)** con alcance, fechas y límites. Este enfoque además **genera confianza** y diferencia en la venta.