# Benchmark de mercado (validación externa) — julio 2026

Fuentes consultadas el **27 de julio de 2026**. Sirve para calibrar el catálogo de FronterIA-Lab frente a precios y demanda reales, no para copiar a la competencia.

## 1. Demanda y tamaño de mercado (México)

| Señal | Dato | Fuente |
|---|---|---|
| Gasto empresarial en IA México 2025 | **32,884 MDP** | IDC / Dell — [El Economista](https://www.eleconomista.com.mx/tecnologia/mercado-inteligencia-artificial-mexico-alcanzara-valor-32-884-millones-pesos-20251110-785896.html) |
| Proyección ~2028–2029 | **~110,535 MDP** | IDC (mismas notas) |
| Prioridad estratégica: IA privada/soberana | **95%** de orgs la ven como parte importante de su estrategia | [NTT DATA — Global AI Report 2026](https://mexico.nttdata.com/insights/blog/entornos-hibridos-para-la-ia-privada-y-soberana) |
| Cargas críticas en privado/on-prem | **97%** | NTT DATA (mismo) |
| Déficit talento TI México | **>110,000** perfiles (ciber, datos, IA, software) | [AMITI Pulso jul 2025](https://amiti.org.mx/13020/pulso-amiti-julio-2025/) |
| Regulación datos | LFPDPPP + énfasis en sistemas automatizados / DPIA | [Magokoro — regulación IA MX 2026](https://www.magokoro.mx/blog/regulacion-ia-mexico-ley-2026); texto legal SEP |

**Lectura para FronterIA:** el mercado no está “esperando otro chatbot cloud”. La cola de valor está en **privacidad, on-prem, cumplimiento y verticales regulados/industriales**. Eso alinea con la marca.

## 2. Precios de implementación RAG / agentes en México (2026)

Rangos publicados por proveedores/agencias (cloud + on-prem mezclados):

| Tier / oferta | Rango MXN | Plazo típico | Fuente |
|---|---|---|---|
| RAG básico (FAQ/catálogo, API cloud) | $15,000 – $35,000 | 2–3 sem | [AddWebTech](https://add.com.mx/rag-inteligencia-artificial-empresa/) |
| RAG profesional (+CRM/ERP) | $50,000 – $120,000 | 4–8 sem | AddWebTech |
| RAG enterprise / on-prem multi-agente | $150,000+ | 2–4 meses | AddWebTech |
| RAG “básico” boutique (hasta 1k docs) | $150,000 – $300,000 | 6–8 sem | [Magokoro](https://www.magokoro.mx/blog/rag-empresas-documentos-ia) |
| RAG mediano / avanzado | $300,000 – $1,500,000 | 2–6 meses | Magokoro |
| Agente preconstruido + config | $15,000 – $40,000 | — | [AddWebTech agentes](https://add.com.mx/agentes-de-inteligencia-artificial-para-empresas/) |
| Agencia a medida | $35,000 – $120,000 (+ recurrente) | — | AddWebTech agentes |
| Automatización (chatbot, agente, SAT, etc.) | $40,000 – $500,000+ | 1–8 sem | [Duotach](https://duotach.com/en/blog/cuanto-cuesta-automatizar-ia-mexico) |

Competidor directo **on-prem físico** (Monterrey):

| Plan data[silo] | Setup | Recurrente | Hardware (est.) | Fuente |
|---|---|---|---|---|
| Asistente | $35,000 | $5,400 / mes | ~$40,000 | [datasilo.mx](https://datasilo.mx/) |
| Profesional | $95,000 | $9,000 / mes | ~$93,000 | datasilo.mx |
| Enterprise | a medida | desde $18,000 / mes | desde ~$120,000 | datasilo.mx |

## 3. Productos digitales y formación (LATAM / global)

| Producto | Precio | Nota | Fuente |
|---|---|---|---|
| Local AI Master — RAG Starter Kit (local Ollama+Chroma) | **$29 USD** (antes $79) | Incluye playbook de monetización: pilotos **$1,500–$12,000 USD** + **$300–$1,500 USD/mes** | [localaimaster.com](https://localaimaster.com/store/rag-starter-kit) |
| Masterclass RAG (TechXpert) | **~$40–50 USD** | 4 h | [techxpert.guru](https://techxpert.guru/programas/rag-ia-sobre-tus-propios-documentos/) |
| Curso RAG empresa (ES) | **€780–900** | 18 h en vivo | [dssolucionesdigitales.es](https://dssolucionesdigitales.es/curso-aplicaciones-rag/) |
| Taller IA local + RAG (UTN Argentina) | **~$244,000 ARS** (transfer) | Enfoque soberanía / Ollama | [aprenderonline.frrq.utn.edu.ar](https://aprenderonline.frrq.utn.edu.ar/curso/taller-de-inteligencia-artificial-local-y-privada-con-rag/) |
| Kits/boilerplates Gumroad (mercado) | $19 – $189 (hasta $999 SaaS kits) | Tráfico propio = ~90% ventas | Investigación interna + listings 2026 |

## 4. Tarifas freelance / consultoría (referencia internacional 2026)

| Rol | Rango | Fuente |
|---|---|---|
| Mid RAG / LLM apps (Upwork) | $50 – $100 / h | [adsnipper / Upwork AI rates](https://adsnipper.com/blog/upwork-ai-developer-hourly-rate/) |
| Senior RAG / agentes | $150 – $400 / h | [AI Pulse](https://theaimarketpulse.com/insights/ai-consulting-rates-2026/), [Metageeks](https://www.metageeks.tech/insights/ai-consultant-hourly-rate) |
| Directo (fuera de marketplace) | suele +30–100% vs Upwork | Zen van Riel / Metageeks |

**Para México / LATAM directo:** anclar en **USD** en proyectos internacionales y **MXN** locales; no competir en el piso de Upwork ($25–45/h).

## 5. Implicaciones para el catálogo FronterIA

| Oferta actual (catálogo) | Vs mercado | Veredicto |
|---|---|---|
| Diagnóstico $40–100k MXN | Magokoro consultoría $8–15k; AddWebTech no publica diagnóstico separado | **Alto pero defendible** si entrega arquitectura + corpus + roadmap escrito. Para cash inmediato: versión **express $12–25k** (2–4 h + informe corto). |
| Asistente Esencial $450k + $35k/mes | data[silo] ~$35k+$5.4k; AddWebTech enterprise $150k+; Magokoro básico $150–300k | **Premium extremo**. Solo cierra con industria/regulados y demo fuerte. Necesita **escalera de entrada** ($80–180k piloto / “RAG Express”). |
| Gabinete $90–600k | Sin peer público barato; Siemens/GE son enterprise cloud | **Nicho válido**, ciclo largo → no priorizar para semana 1. |
| Habilitación $90–220k | Talleres UTN/TechXpert mucho más baratos | Catálogo = **in-company**. Paralelo: taller MCC $10–20k/grupo (ya investigado). |
| White-label $90–220k/instancia | Encaja con canal MSP/integradores | Estratégico; no es primer peso. |

### Regla de oro de precios (actualizada)

1. **No bajar el catálogo premium** para “parecer competitivo” con cloud barato: el posicionamiento es soberanía + industria.
2. **Sí publicar una escalera de entrada** (diagnóstico express, piloto RAG, taller MCC, producto digital) que cobre en días/semanas.
3. Cada oferta barata debe tener **upsell documentado** hacia el catálogo.
4. Facturar **CFDI + IVA**; anclar USD en clientes fuera de México.
