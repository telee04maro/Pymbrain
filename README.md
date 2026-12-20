<p align="center"><img src="docs/negocio/pymbrain/logo-simple.png" alt="pymbrain" width="480"></p>

# Pymbrain — un equipo de agentes de IA para toda tu pyme

**Encuentra por qué una pyme pierde dinero o clientes, cruzando lo que ve cada área, y actúa**: reclama cobros, valida precios, propone el plan a 7, 30 y 90 días y, un mes después, **mide si funcionó**.

> **Tu negocio grita, nosotros escuchamos.**
>
> Cada proveedor ve su parte; Pymbrain ve la causa.

Proyecto del equipo EscuadronMCP para el hackathon **IA First** de Talent Land España (Málaga, 24–25/11/2026), reto **04 «La IA como servicio: agentes inteligentes que actúan»**.


---

## 1. Cómo usarlo: ver la demo en 5 minutos

### Requisitos
- [**uv**](https://docs.astral.sh/uv/getting-started/installation/), que instala por sí solo Python 3.13 y las dependencias exactas.
- Opcional: una clave de Anthropic. **Sin clave, Pymbrain funciona igual en modo reglas** (misma demo, reproducible).

### Instalación (una vez)

```bash
git clone https://github.com/telee04maro/Pymbrain.git
cd Pymbrain
uv sync
cp .env.example .env      # Windows (PowerShell): Copy-Item .env.example .env
```

El archivo `.env` nunca se sube al repositorio (un test lo vigila). Si quieres Claude, escribe ahí `ANTHROPIC_API_KEY`.

### Arrancar

```bash
uv run streamlit run src/vigia/app.py      # panel en http://localhost:8501
```

Pulsa **«Analizar con el equipo de agentes»** y recorre las pestañas:

| Pestaña | Qué verás |
|---|---|
| 1 · Tu empresa | La clínica de ejemplo (ficticia) o **«Tu empresa»**: entrevista + tus Excel/CSV con plantillas |
| 2 · Expertos | Lo que ve cada agente, con su evidencia: caja para 9 días, oferta de la competencia a 20 €, 59 % de consultas fuera de horario… |
| 3 · Causa y plan | **La causa cruzada**, de qué especialistas sale y las hipótesis descartadas («no es la temporada») |
| 4 · Actuar | El plan a 7/30/90 días: lo que hace solo, lo que espera tu aprobación y lo que va a una persona |
| 5 · ¿Funcionó? | Qué indicadores se movieron. Un cobro solo cuenta si **aparece en el banco**; lo demás dice «coincide», no «lo causó», y lo que no se hizo no se mide |
| 6 · Transparencia | Qué vio, decidió e hizo cada agente, y el coste de cada llamada a Claude |
| 7 · WhatsApp | El asistente de WhatsApp registra consultas en el ERP de demo **sin duplicar** |
| 8 · Clientes | **Una ficha por cliente** con lo que sabe cada agente (deuda, consultas, reclamaciones), unida por correo o teléfono. Si un cliente debe dinero y tiene una consulta sin atender: «contéstale antes de reclamarle» |

| Quiero… | Comando |
|---|---|
| El mismo recorrido en la consola | `uv run python -m vigia` |
| Forzar modo reglas aunque haya clave | `VIGIA_USE_AI=0` en `.env` |
| La API del ERP de demo para el asistente de WhatsApp | `uv run python -m vigia.connectors.http_api` (`VIGIA_ERP_TOKEN` obligatorio) |
| Regenerar la clínica sintética | `uv run python -m vigia.data.synthetic` |
| Probar la clave de BALTER (solo lectura, con visto bueno) | `uv run python -m vigia.connectors.balter_probe --autorizado` |

---

## 2. Qué hace (para quien no ha visto el código)

### Qué problema resuelve
La gestión de una pyme está repartida: la gestoría ve los impuestos, la agencia las redes, el Excel las cuentas. **Nadie cruza la información**, así que los problemas se detectan tarde y se atacan por el lado equivocado.

### El caso de la demo: una clínica de fisioterapia de Málaga (ficticia)

| Agente | Fuentes propias | Qué ve |
|---|---|---|
| 💶 **Finanzas** | Facturas, extracto bancario, sesiones por mes | Caja para **9 días**; **10.554 €** vencidos; una aseguradora paga a 95 días; particulares **−15,4 %**, no estacional |
| 🔎 **Competencia y mercado** | Anuncios de Meta, precios, reseñas, buscadores | La clínica de al lado anuncia **primera sesión a 20 €** desde hace 18 días; el **86 %** de las reseñas recientes se quejan de la espera |
| 💬 **Atención y captación** | Consultas del ERP/CRM (escribe el asistente de WhatsApp) | **59 %** de las consultas llegan fuera de horario, tardan **12 h** frente a 0,4 h y se pierde el **41 %** frente al 0 % |
| 🧭 **Coordinador** | Los hallazgos de los tres | **Causa:** se pierden particulares por precio y por espera, también de noche, y la caja no aguanta una guerra de precios |

**El plan:** reclamar a la aseguradora (7 días), activar el asistente de WhatsApp fuera de horario, contraoferta a **30 €** — finanzas comprobó que a 20 € no deja margen — (30 días) y reorganizar la agenda (90 días). Después, medir.

### Actúa, con control

| Nivel | Ejemplos |
|---|---|
| **Actúa solo** | Recordatorio amable de pago |
| **Propone y una persona aprueba** | Reclamación formal, precios, campañas, activar el asistente |
| **Lo hace una persona, con fecha** | Asignar consultas, responder reseñas |
| **Deriva a un experto** | Previsión de caja con el asesor |

Los correos se identifican como escritos por IA, nunca se envían dos veces y en la demo van a `outbox/` (o solo a un buzón de prueba).

### Verificación honesta
- **Las reglas calculan; la IA interpreta.** Dinero, plazos y prioridad son código determinista con `Decimal`.
- **Desconocido no es cero:** lo que falta aparece como «sin datos» o «lo que me falta».
- **Una acción no es una prueba:** una factura solo se da por cobrada si **el pago cuadra con el banco**; el resto de indicadores dice «coincide», no «lo causó».
- **Todo lo que propone la IA se valida:** un precio que no está en el anuncio, una causa que cita un hallazgo inexistente o un correo con un importe inventado se rechazan; una salida fuera del esquema vuelve al modo reglas.

---

## 3. Coste, adaptación y seguridad

### 💶 Es barato (medido con Claude real el 24/11/2026)

| Concepto | Coste |
|---|---|
| **Un análisis** (Haiku 5.5 lee anuncios y reseñas, Opus 5.5 cruza) | **0,04 $**, 14–20 s, 3 llamadas |
| Recorrido completo con 2 correos redactados por Claude | **0,067 $**, 6 llamadas |
| **Por empresa y mes** (un análisis semanal) | ≈ **0,30 $**, frente a una suscripción desde 99 € |
| Tope de gasto por ejecución | `AI_BUDGET_USD` (0,50 $); al alcanzarlo, reglas |
| Sin clave de IA | 0 $: misma demo en modo reglas |

**Lo que escribe Claude se comprueba contra los datos:** cada cifra (con su unidad), cada fecha; una cuenta bancaria, un enlace o un teléfono que no estén en los datos descartan el texto. Con Claude real, 3 causas y 2 correos aceptados y ninguno descartado; con textos inventados, los tests demuestran que se descartan. Claude no ve los nombres de quien debe dinero ([datos personales](docs/datos-personales.md)).

### 🧩 Se adapta a cada empresa
- **«Tu empresa»:** entrevista inicial y Excel/CSV con plantillas en español (facturas, banco, ventas, consultas, reseñas, competidores). Cada fila se valida; los errores salen como avisos con su número de fila.
- **ERP/CRM:** mediante el contrato `CrmConnector`. El ERP de demo tiene la forma de BALTER y una API con token para el asistente de WhatsApp ([contrato](docs/integracion-whatsapp-erp.md)).
- **Asistente de WhatsApp** (`whatsapp-hack/`, [guía](whatsapp-hack/README.md)): Zernio → Hermes → ERP de demo de Pymbrain. Una consulta por conversación, sin duplicados; el agente de atención y captación la mide. BALTER, solo con permiso por escrito.
- **BALTER real:** su API v1 no permite leer oportunidades, así que hoy entran por exportación a «Tu empresa». La clave se probó en solo lectura (HTTP 200) sin tocar datos personales ([configuración](docs/integracion-balter.md)).
- **Un especialista nuevo** se añade implementando `Specialist` y registrándolo en `pipeline.default_specialists()`, sin tocar el coordinador.

### 🔒 Seguridad
- Credenciales solo en `.env`; un test impide que la plantilla `.env.example` lleve secretos.
- **Datos 100 % sintéticos:** clínica, aseguradoras y competidores son ficticios, como exigen las bases.
- Lo que llega de terceros (anuncios, reseñas) es dato, nunca instrucción: el sistema prohíbe obedecer órdenes escondidas.
- La API del ERP escucha solo en `127.0.0.1` por defecto, exige token y nunca devuelve trazas.

---

## 4. Cómo funciona (vista general)

```mermaid
flowchart LR
    A[Datos de la empresa<br/>Excel, banco, ERP] --> F[Finanzas]
    M[Anuncios, precios,<br/>reseñas, buscadores] --> C[Competencia]
    W[WhatsApp → ERP] --> T[Atención y captación]
    F --> K[Coordinador:<br/>causa cruzada]
    C --> K
    T --> K
    K --> P[Plan 7 / 30 / 90 días]
    P --> X[Acciones por niveles<br/>de autonomía]
    X --> R[Un mes después:<br/>¿se movió el indicador?]
    R --> P
```

### Glosario

| Término | Significado |
|---|---|
| **Hallazgo** | Lo que ve un especialista, con su evidencia (dato, fuente y fecha), confianza, impacto, esfuerzo y urgencia |
| **Causa cruzada** | Una explicación que solo aparece al juntar hallazgos de varias áreas |
| **Re-medición** | Comprobar un mes después si el indicador objetivo de cada acción se movió |
| **Modo reglas** | Funcionamiento sin IA: mismos cálculos, textos fijos |
| **Ficha única de cliente** | Lo que sabe cada agente de un mismo cliente, unido por correo o teléfono (pestaña 8) |

---


## 5. Desarrollo y pruebas

El módulo Python conserva el nombre interno `vigia` y las variables `VIGIA_*` para mantener la compatibilidad con las instalaciones existentes.

```bash
uv sync --locked
uv run ruff check .
uv run mypy src tests
uv run pytest
```

Usa los datos sintéticos de `data/demo/`. Mantén las credenciales en tu archivo local `.env` y la configuración del asistente en `whatsapp-hack/config.json`. Si compartes una clave por error, revócala y genera otra antes de continuar.
