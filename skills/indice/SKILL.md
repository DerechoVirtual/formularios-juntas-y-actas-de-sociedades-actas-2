---
name: indice
description: "Índice de los 57 formularios de Juntas, consejos y actas de sociedades de capital — Actas, estatutos y escrituras II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Juntas, consejos y actas de sociedades de capital — Actas, estatutos y escrituras II: índice de formularios

> Plugin `formularios-juntas-y-actas-de-sociedades-actas-2` · 57 formularios · normativa revisada el 25-11-2026.

## Qué es

Para la vida orgánica de las SL y SA: convocatorias de junta general, actas y listas de asistencia, certificaciones de acuerdos, representación y voto, sesiones y acuerdos del consejo de administración, y su elevación a público e inscripción.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-juntas-y-actas-de-sociedades-actas-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-juntas-y-actas-de-sociedades`: Demandas y solicitudes, Contestaciones y oposiciones, Escritos de trámite y Comunicaciones y cartas
- `formularios-juntas-y-actas-de-sociedades-actas-1`: Actas, estatutos y escrituras I
- `formularios-juntas-y-actas-de-sociedades-actas-3`: Actas, estatutos y escrituras III
- `formularios-juntas-y-actas-de-sociedades-contratos`: Contratos y pactos

### Estatutos, actas, certificaciones y escrituras (57)

| Código | Formulario | Skill |
|---|---|---|
| MER-0005 | Certificación de no aprobación de cuentas anuales para evitar el cierre registral de SL o SA | `certificacion-no-aprobacion-cuentas-anuales-evitar-mer-0005` |
| MER-0010 | Acta notarial de titularidad real de una SL o SA | `acta-notarial-titularidad-real-sl-sa-mer-0010` |
| MER-0014 | Certificación del acuerdo de crear una sucursal en el extranjero de una SA unipersonal | `certificacion-acuerdo-crear-sucursal-extranjero-sa-mer-0014` |
| MER-0015 | Acta de la decisión de crear una sucursal en el extranjero de una SA unipersonal | `acta-decision-crear-sucursal-extranjero-sa-unipersonal-mer-0015` |
| MER-0018 | Acta de junta general de SA que aprueba el balance final de liquidación y cesa a los liquidadores | `acta-junta-general-sa-aprueba-balance-final-mer-0018` |
| MER-0021 | Acta de junta general extraordinaria y universal de SL que acuerda emitir obligaciones | `acta-junta-general-extraordinaria-universal-sl-acuerda-mer-0021` |
| MER-0023 | Acta notarial de una junta universal de SL | `acta-notarial-junta-universal-sl-mer-0023` |
| MER-0025 | Acta de junta general de SL que aprueba las cuentas anuales y el reparto de beneficios | `acta-junta-general-sl-aprueba-cuentas-anuales-reparto-mer-0025` |
| MER-0040 | Certificación del acuerdo de aumento de capital de una SL | `certificacion-acuerdo-aumento-capital-sl-mer-0040` |
| MER-0054 | Anuncio de convocatoria de junta de SL para modificar los estatutos | `anuncio-convocatoria-junta-sl-modificar-estatutos-mer-0054` |
| MER-0065 | Certificación de los administradores de SL de que ningún acreedor se ha opuesto | `certificacion-administradores-sl-ningun-acreedor-ha-mer-0065` |
| MER-0070 | Certificación de acuerdos del consejo de administración de una SL o SA | `certificacion-acuerdos-consejo-administracion-sl-sa-mer-0070` |
| MER-0071 | Acta de junta general que acuerda reactivar una sociedad disuelta | `acta-junta-general-acuerda-reactivar-sociedad-disuelta-mer-0071` |
| MER-0076 | Acta de reunión del consejo de administración de una SL o SA | `acta-reunion-consejo-administracion-sl-sa-mer-0076` |
| MER-0077 | Certificación de los acuerdos de junta de SA adoptados ante notario | `certificacion-acuerdos-junta-sa-adoptados-ante-notario-mer-0077` |
| MER-0078 | Acta notarial de la firma de las acciones de una SA | `acta-notarial-firma-acciones-sa-mer-0078` |
| MER-0080 | Acta notarial de la junta general de una SA | `acta-notarial-junta-general-sa-mer-0080` |
| MER-0085 | Certificación de pérdida del carácter unipersonal de una SL o SA | `certificacion-perdida-caracter-unipersonal-sl-sa-mer-0085` |
| MER-0109 | Certificación de unipersonalidad sobrevenida de una SL o SA | `certificacion-unipersonalidad-sobrevenida-sl-sa-mer-0109` |
| MER-0122 | Acta de junta general de una sociedad unipersonal | `acta-junta-general-sociedad-unipersonal-mer-0122` |
| MER-0124 | Acta del consejo de SL que distribuye cargos, delega facultades y otorga poderes | `acta-consejo-sl-distribuye-cargos-delega-facultades-mer-0124` |
| MER-0125 | Certificación de cambio de socio único en una SL unipersonal | `certificacion-cambio-socio-unico-sl-unipersonal-mer-0125` |
| MER-0127 | Certificación bancaria del depósito de aportaciones dinerarias al capital social | `certificacion-bancaria-deposito-aportaciones-mer-0127` |
| MER-0128 | Anuncios de convocatoria de junta de SA para aprobar las cuentas anuales | `anuncios-convocatoria-junta-sa-aprobar-cuentas-anuales-mer-0128` |
| MER-0136 | Anuncio de junta de SA para acordar reducción y aumento de capital simultáneos | `anuncio-junta-sa-acordar-reduccion-aumento-capital-mer-0136` |
| MER-0138 | Anuncio de junta de SA para aumentar capital excluyendo el derecho de suscripción preferente | `anuncio-junta-sa-aumentar-capital-excluyendo-derecho-mer-0138` |
| MER-0139 | Anuncio de convocatoria de junta general ordinaria de una sociedad cotizada | `anuncio-convocatoria-junta-general-ordinaria-sociedad-mer-0139` |
| MER-0166 | Acta del consejo de SA que cesa y nombra director general y revoca y otorga poderes | `acta-consejo-sa-cesa-nombra-director-general-revoca-mer-0166` |
| MER-0168 | Certificación de la delegación de facultades del consejo de administración de una SA | `certificacion-delegacion-facultades-consejo-mer-0168` |
| MER-0172 | Certificación de acuerdos del socio único de una sociedad anónima unipersonal | `certificacion-acuerdos-socio-unico-sociedad-anonima-mer-0172` |
| MER-0187 | Certificación del acuerdo de creación o extinción de prestaciones accesorias en una SL | `certificacion-acuerdo-creacion-extincion-prestaciones-mer-0187` |
| MER-0197 | Certificación del acuerdo de aumento de capital de una sociedad anónima | `certificacion-acuerdo-aumento-capital-sociedad-anonima-mer-0197` |
| MER-0204 | Certificación de la decisión del socio único de una SLU que aprueba las cuentas anuales | `certificacion-decision-socio-unico-slu-aprueba-cuentas-mer-0204` |
| MER-0206 | Acta del consejo de una SA sobre transmisión de acciones y propuesta de ampliación de capital | `acta-consejo-sa-sobre-transmision-acciones-propuesta-mer-0206` |
| MER-0207 | Acta de una reunión del consejo de administración de una SL o SA | `acta-reunion-consejo-administracion-sl-sa-mer-0207` |
| MER-0213 | Acta del consejo de una SA que nombra un consejero por cooptación tras un fallecimiento | `acta-consejo-sa-nombra-consejero-cooptacion-tras-mer-0213` |
| MER-0216 | Certificación de los acuerdos de la junta general extraordinaria de una sociedad anónima | `certificacion-acuerdos-junta-general-extraordinaria-mer-0216` |
| MER-0219 | Anuncio de convocatoria de junta de una SA para cuentas anuales, cambio de objeto y de denominación | `anuncio-convocatoria-junta-sa-cuentas-anuales-cambio-mer-0219` |
| MER-0221 | Certificación del acta de junta universal de una SA que autoriza la venta de acciones | `certificacion-acta-junta-universal-sa-autoriza-venta-mer-0221` |
| MER-0225 | Acta del consejo de una SA que delega facultades y nombra consejero delegado o comisión ejecutiva | `acta-consejo-sa-delega-facultades-nombra-consejero-mer-0225` |
| MER-0233 | Acta de junta general de una SL, modelo general | `acta-junta-general-sl-modelo-general-mer-0233` |
| MER-0234 | Acta de junta general de una SL que acuerda la disolución | `acta-junta-general-sl-acuerda-disolucion-mer-0234` |
| MER-0239 | Certificación del acuerdo de junta de cese y nombramiento de administradores de una SL | `certificacion-acuerdo-junta-cese-nombramiento-mer-0239` |
| MER-0243 | Acta de junta universal de una SL, modelo general | `acta-junta-universal-sl-modelo-general-mer-0243` |
| MER-0244 | Certificación del acuerdo de aprobación de las cuentas anuales de una SL | `certificacion-acuerdo-aprobacion-cuentas-anuales-sl-mer-0244` |
| MER-0248 | Acta de junta general de una SL que acuerda disolver y liquidar la sociedad a la vez | `acta-junta-general-sl-acuerda-disolver-liquidar-mer-0248` |
| MER-0252 | Acta de junta general de una SL que aprueba la liquidación de la sociedad | `acta-junta-general-sl-aprueba-liquidacion-sociedad-mer-0252` |
| MER-0254 | Certificación del acuerdo de aprobación de las cuentas anuales de una sociedad anónima | `certificacion-acuerdo-aprobacion-cuentas-anuales-mer-0254` |
| MER-0276 | Acta del consejo de administración de una SL que acuerda crear una sucursal | `acta-consejo-administracion-sl-acuerda-crear-sucursal-mer-0276` |
| MER-0281 | Acta de la junta constituyente en la fundación sucesiva de una sociedad anónima | `acta-junta-constituyente-fundacion-sucesiva-sociedad-mer-0281` |
| MER-0284 | Acta de junta general universal ordinaria de una sociedad anónima | `acta-junta-general-universal-ordinaria-sociedad-anonima-mer-0284` |
| MER-0285 | Certificación de los acuerdos de la junta general ordinaria, universal o no, de una sociedad anónima | `certificacion-acuerdos-junta-general-ordinaria-mer-0285` |
| MER-0287 | Acta de junta general de una SA que acuerda emitir obligaciones convertibles o no convertibles | `acta-junta-general-sa-acuerda-emitir-obligaciones-mer-0287` |
| MER-0291 | Acta de junta general extraordinaria de una SA que acuerda la liquidación de la sociedad | `acta-junta-general-extraordinaria-sa-acuerda-mer-0291` |
| MER-0293 | Acta de junta general extraordinaria de una SA que acuerda la disolución | `acta-junta-general-extraordinaria-sa-acuerda-disolucion-mer-0293` |
| MER-0299 | Acta del consejo de administración de una SA que acuerda crear una sucursal | `acta-consejo-administracion-sa-acuerda-crear-sucursal-mer-0299` |
| MER-0302 | Acta de junta general extraordinaria de una SA que acuerda disolver y liquidar la sociedad a la vez | `acta-junta-general-extraordinaria-sa-acuerda-disolver-mer-0302` |
