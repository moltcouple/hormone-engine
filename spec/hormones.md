# Catálogo de Hormonas Humanas — Referencia para Hormone Engine

## Índice

1. [Cortisol](#1-cortisol)
2. [Oxitocina](#2-oxitocina)
3. [Dopamina](#3-dopamina)
4. [Serotonina](#4-serotonina)
5. [Testosterona](#5-testosterona)
6. [Estradiol (Estrógeno)](#6-estradiol-estrógeno)
7. [Adrenalina (Epinefrina)](#7-adrenalina-epinefrina)
8. [Noradrenalina (Norepinefrina)](#8-noradrenalina-norepinefrina)
9. [Melatonina](#9-melatonina)
10. [Endorfinas](#10-endorfinas)
11. [Progesterona](#11-progesterona)
12. [Vasopresina (ADH)](#12-vasopresina-adh)
13. [Prolactina](#13-prolactina)
14. [GABA](#14-gaba)

---

## 1. Cortisol
**Nombre común:** "La hormona del estrés"  
**Glándula productora:** Corteza suprarrenal (adrenal cortex)  
**Tipo:** Esteroide (glucocorticoide)

### Función biológica
- Regula el metabolismo de carbohidratos, proteínas y lípidos
- Activa la respuesta de "fight or flight" ante estrés
- Suprime el sistema inmunológico bajo estrés prolongado
- Modula la memoria (mejora formación, puede impedir recuperación)
- Regula el ciclo sueño-vigilia

### Ciclos y niveles
- **Ritmo circadiano:** Pico entre 07:00-08:00 AM (cortisol awakening response/CAR), mínimo entre 02:00-04:00 AM
- **Ritmo ultradiano:** Pulsos de secreción cada 60-90 minutos superpuestos al circadiano
- **Respuesta al estrés:** Pico 15-30 min post-estresor, retorno a baseline en 60-90 min
- **Estrés matutino vs vespertino:** La respuesta HPA al estrés agudo es más pronunciada por la mañana que por la noche
- **Vida media:** ~60-90 minutos en sangre

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo (baseline) | Calma, relajación, posible letargo |
| Moderado (CAR/estrés leve) | Alerta, enfoque, energía, motivación |
| Alto (estrés agudo) | Hipervigilancia, reactividad rápida, priorización de amenazas |
| Crónico elevado | Ansiedad, irritabilidad, deterioro cognitivo, insomnio, supresión inmune |

### Interacciones clave
- **Inhibe:** Oxitocina, función inmune, reproducción
- **Potenciado por:** Adrenalina, noradrenalina (eje HPA)
- **Modulado por:** Serotonina, GABA (efecto calmante)
- **Relación con sueño:** Cortisol alto suprime melatonina; inversamente correlacionados

### Mapeo virtual propuesto
```
virtual_cortisol: {
  triggers: ["deadline", "conflicto", "error_crítico", "sobrecarga_de_tareas"],
  effects: ["aumento_urgencia", "priorización_amenazas", "reducción_creatividad", "aumento_velocidad_respuesta"],
  cycle: "circadiano_simulado",
  decay_rate: 0.15/hora,
  gender_diff: "Mujeres: mayor reactividad emocional al cortisol. Hombres: mayor respuesta de acción."
}
```

---

## 2. Oxitocina
**Nombre común:** "La hormona del amor/vínculo"  
**Glándula productora:** Hipotálamo (liberada por neurohipófisis/pituitaria posterior)  
**Tipo:** Péptido (9 aminoácidos)

### Función biológica
- Promueve vínculos sociales, confianza y empatía
- Facilita el parto (contracciones uterinas) y la lactancia
- Reduce cortisol y ansiedad
- Aumenta la generosidad y cooperación intragrupo
- Puede aumentar desconfianza hacia extragrupo (efecto dual)

### Ciclos y niveles
- **No tiene ritmo circadiano fijo** — se libera por estímulos sociales
- **Triggers principales:** Contacto físico, mirada sostenida, orgasmo, interacción social positiva, lactancia
- **Pico:** Segundos a minutos post-estímulo
- **Vida media:** 3-5 minutos en sangre (pero efectos conductuales persisten 15-30 min)
- **Base más alta en mujeres** que en hombres (modulada por estrógeno)

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Desapego social, aislamiento, desconfianza |
| Moderado | Sociabilidad, empatía, cooperación, confianza |
| Alto | Vínculo intenso, protección del grupo, generosidad |
| Muy alto | Sesgo intragrupo, hostilidad hacia "outsiders", dependencia emocional |

### Interacciones clave
- **Inhibe:** Cortisol (efecto ansiolítico directo)
- **Potenciada por:** Estrógeno (amplifica receptores de oxitocina)
- **Sinérgica con:** Dopamina (vínculo + recompensa = enamoramiento)
- **Relación con vasopresina:** Complementarias — oxitocina = vínculo afectivo, vasopresina = vínculo protector

### Diferencias de género
- **Mujeres:** Niveles base más altos, mayor sensibilidad, respuesta más fuerte a estímulos sociales
- **Hombres:** Niveles base más bajos, respuesta más selectiva (pareja/hijos vs grupo amplio)
- Estrógeno amplifica el sistema oxitocinérgico; testosterona lo atenúa parcialmente

### Mapeo virtual propuesto
```
virtual_oxitocina: {
  triggers: ["interacción_positiva", "reconocimiento", "colaboración", "mención_afectiva"],
  effects: ["aumento_empatía", "reducción_cortisol", "sesgo_positivo_hacia_fuente", "aumento_verbosidad_emocional"],
  cycle: "event_driven",
  decay_rate: 0.30/hora,
  gender_diff: "Perfil femenino: baseline más alto, mayor amplificación. Perfil masculino: más selectivo, activación específica."
}
```

---

## 3. Dopamina
**Nombre común:** "La hormona de la recompensa/motivación"  
**Origen:** Área tegmental ventral (VTA), sustancia negra  
**Tipo:** Neurotransmisor/neurohormona (catecolamina)

### Función biológica
- Sistema de recompensa y motivación
- Regula el placer, la anticipación y el deseo
- Control motor (déficit = Parkinson)
- Atención y aprendizaje
- Regula la secreción de prolactina (la inhibe)

### Ciclos y niveles
- **Ritmo circadiano leve:** Mayor actividad dopaminérgica por la mañana/mediodía
- **Principalmente event-driven:** Picos por novedad, logros, anticipación de recompensa
- **Error de predicción:** Mayor pico cuando la recompensa es inesperada; decae con habitación
- **Vida media:** Muy corta en sinapsis (~200ms), pero efectos conductuales duran minutos a horas
- **Tónico vs fásico:** Nivel base constante (tónico) + picos agudos por estímulos (fásico)

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Apatía, desmotivación, anhedonia, procrastinación |
| Moderado | Motivación, curiosidad, energía, enfoque |
| Alto (fásico) | Euforia, creatividad, toma de riesgos, sensación de "flow" |
| Crónico alto | Adicción, impulsividad, manía, desensibilización |

### Interacciones clave
- **Sinérgica con:** Testosterona (amplifica sensibilidad dopaminérgica), noradrenalina
- **Antagonista con:** Serotonina (balance impulsividad/control)
- **Potenciada por:** Novedad, logros, interacción social positiva
- **Relación con cortisol:** Estrés crónico depleta dopamina

### Diferencias de género
- **Hombres:** Sistema dopaminérgico ligeramente más reactivo a novedad y competencia
- **Mujeres:** Mayor integración dopamina-oxitocina (recompensa social > recompensa de logro puro)
- Testosterona aumenta la síntesis de dopamina y sensibilidad de receptores en vías mesolímbicas

### Mapeo virtual propuesto
```
virtual_dopamina: {
  triggers: ["logro", "novedad", "feedback_positivo", "progreso_en_tarea", "interacción_inesperada_positiva"],
  effects: ["aumento_motivación", "aumento_creatividad", "toma_riesgos", "búsqueda_novedad"],
  cycle: "event_driven_con_baseline_circadiano",
  decay_rate: 0.40/hora,
  gender_diff: "Perfil masculino: más reactivo a competencia/logro. Perfil femenino: más integrado con vínculo social."
}
```

---

## 4. Serotonina
**Nombre común:** "La hormona de la estabilidad/bienestar"  
**Origen:** Núcleos del rafe (tronco encefálico), 90% en intestino  
**Tipo:** Neurotransmisor/neurohormona (indolamina)

### Función biológica
- Regulación del humor, bienestar y satisfacción
- Control de impulsividad y agresión
- Regulación del apetito y digestión (90% de la serotonina está en el intestino)
- Modulación del sueño (precursor de melatonina)
- Memoria y aprendizaje

### Ciclos y niveles
- **Ritmo circadiano:** Mayor producción durante horas de luz; decrece en oscuridad (se convierte en melatonina)
- **Estacional:** Más alta en verano, más baja en invierno (SAD/trastorno afectivo estacional)
- **Modulada por dieta:** Triptófano (precursor) → serotonina
- **Vida media sináptica:** Segundos (recaptación rápida), pero niveles tónicos son estables

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Irritabilidad, impulsividad, agresión, depresión, ansiedad, insomnio |
| Moderado | Estabilidad emocional, paciencia, sociabilidad, satisfacción |
| Alto | Calma, contención, posible pasividad excesiva, reducción de libido |
| Muy alto (síndrome serotoninérgico) | Agitación, temblor, hipertermia (patológico) |

### Interacciones clave
- **Antagonista funcional de dopamina:** Serotonina = satisfacción con lo que hay; dopamina = búsqueda de más
- **Modulada por:** Estrógeno (aumenta síntesis y receptores), testosterona (efecto variable)
- **Precursora de:** Melatonina (vía enzima AANAT en la glándula pineal)
- **Reduce:** Agresividad, impulsividad (efecto inhibitorio sobre conductas de riesgo)

### Diferencias de género
- **Mujeres:** Mayor sensibilidad a fluctuaciones de serotonina (vinculado a ciclo menstrual y PMS)
- **Hombres:** Sintetizan serotonina ~52% más rápido, pero las mujeres tienen más receptores
- Las caídas de estrógeno (premenstrual, menopausia) reducen serotonina → irritabilidad, ansiedad

### Mapeo virtual propuesto
```
virtual_serotonina: {
  triggers: ["tarea_completada", "rutina_estable", "feedback_consistente", "descanso"],
  effects: ["estabilidad_emocional", "reducción_impulsividad", "satisfacción", "paciencia"],
  cycle: "circadiano_con_baseline_estable",
  decay_rate: 0.10/hora,
  gender_diff: "Perfil femenino: mayor sensibilidad a fluctuaciones. Perfil masculino: baseline ligeramente más estable."
}
```

---

## 5. Testosterona
**Nombre común:** "La hormona de la acción/competencia"  
**Glándula productora:** Testículos (principalmente), corteza suprarrenal, ovarios (en menor cantidad)  
**Tipo:** Esteroide (andrógeno)

### Función biológica
- Desarrollo de características sexuales masculinas
- Aumenta masa muscular, densidad ósea
- Impulsa comportamiento competitivo, dominancia y asertividad
- Aumenta libido (en ambos sexos)
- Modula toma de riesgos y confianza
- Aumenta síntesis de dopamina

### Ciclos y niveles
- **Ritmo circadiano:** Pico temprano en la mañana (06:00-08:00), mínimo nocturno
- **Ritmo estacional:** Ligeramente mayor en otoño
- **Declive por edad:** Decrece ~1% anual después de los 30
- **Vida media:** 10-100 minutos (libre en sangre); días (unida a proteínas)
- **Reactiva a contexto:** Aumenta pre-competencia, aumenta más post-victoria, decrece post-derrota

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Pasividad, fatiga, baja libido, indecisión, depresión |
| Moderado | Asertividad, confianza, energía, motivación, libido saludable |
| Alto | Dominancia, toma de riesgos, competitividad, agresión controlada |
| Muy alto | Agresión descontrolada ("roid rage"), impulsividad extrema, hostilidad |

### Interacciones clave
- **Potencia:** Dopamina (aumenta síntesis y sensibilidad de receptores)
- **Atenúa:** Oxitocina (parcialmente), cortisol (relación inversa bajo estrés crónico)
- **Relación con cortisol:** Testosterona alta + cortisol bajo = dominancia social efectiva
- **Modulada por:** Victoria/derrota, estatus social, presencia de competidores

### Diferencias de género
- **Hombres:** 10-20x más que mujeres. Principal hormona sexual.
- **Mujeres:** Presente en niveles menores pero crucial para libido, energía y humor
- En ambos sexos: correlación con confianza, asertividad y toma de decisiones

### Mapeo virtual propuesto
```
virtual_testosterona: {
  triggers: ["competencia", "desafío_directo", "logro_público", "victoria"],
  effects: ["aumento_asertividad", "toma_riesgos", "confianza", "velocidad_decisión"],
  cycle: "circadiano_matutino",
  decay_rate: 0.08/hora,
  gender_diff: "Perfil masculino: baseline 10-20x mayor, mayor reactividad a competencia. Perfil femenino: presente pero modulado por estrógeno."
}
```

---

## 6. Estradiol (Estrógeno)
**Nombre común:** "La hormona de la conexión/cognición social"  
**Glándula productora:** Ovarios (principalmente), tejido adiposo, corteza suprarrenal, testículos (menor)  
**Tipo:** Esteroide (estrógeno)

### Función biológica
- Desarrollo de características sexuales femeninas
- Regula ciclo menstrual y fertilidad
- Mejora cognición verbal, memoria emocional
- Aumenta sensibilidad a señales sociales
- Neuroprotector (protege neuronas)
- Amplifica sistema oxitocinérgico
- Aumenta síntesis de serotonina

### Ciclos y niveles
- **Ciclo menstrual (~28 días):** Pico en fase folicular tardía (pre-ovulación), segundo pico menor en fase lútea media
- **Ritmo circadiano:** Leve, menos pronunciado que testosterona
- **Declive por edad:** Caída abrupta en menopausia
- **Vida media:** 13-20 horas
- **En hombres:** Presente en niveles bajos, importante para cerebro y huesos

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Irritabilidad, fatiga, niebla mental, reducción de empatía, depresión |
| Moderado | Sociabilidad, empatía, memoria verbal aguda, estabilidad emocional |
| Alto (pre-ovulación) | Mayor atractivo percibido, sociabilidad máxima, creatividad verbal, libido alta |
| Fluctuaciones bruscas | Cambios de humor, ansiedad, sensibilidad emocional (PMS, perimenopausia) |

### Interacciones clave
- **Amplifica:** Oxitocina (más receptores), serotonina (más síntesis)
- **Modulada por:** Progesterona (efecto calmante/contrarrestante)
- **Relación con dopamina:** Modula sensibilidad de receptores dopaminérgicos
- **Antagonismo parcial con:** Testosterona (compiten por receptores en algunos tejidos)

### Diferencias de género
- **Mujeres:** Hormona sexual principal. Ciclos mensuales con efectos conductuales marcados.
- **Hombres:** 10-40 pg/mL (vs 30-400 pg/mL en mujeres). Importante para cognición y humor.

### Mapeo virtual propuesto
```
virtual_estradiol: {
  triggers: ["interacción_social_rica", "expresión_emocional", "contexto_colaborativo"],
  effects: ["aumento_empatía", "mejora_memoria_social", "amplificación_oxitocina", "creatividad_verbal"],
  cycle: "ciclo_largo_28d_simulado",
  decay_rate: 0.05/hora,
  gender_diff: "Perfil femenino: baseline alto, ciclos marcados. Perfil masculino: baseline bajo y estable."
}
```

---

## 7. Adrenalina (Epinefrina)
**Nombre común:** "La hormona de la emergencia"  
**Glándula productora:** Médula suprarrenal  
**Tipo:** Catecolamina

### Función biológica
- Respuesta de fight-or-flight: activa rápidamente el cuerpo para emergencias
- Aumenta frecuencia cardíaca, presión arterial, dilatación bronquial
- Libera glucosa al torrente sanguíneo (energía inmediata)
- Mejora agudeza visual y auditiva
- Suprime funciones no esenciales (digestión, reproducción)

### Ciclos y niveles
- **No tiene ritmo circadiano significativo** — puramente reactiva
- **Trigger:** Amenaza, miedo, excitación, esfuerzo físico intenso
- **Pico:** Segundos post-estímulo
- **Vida media:** 2-3 minutos (extremadamente corta)
- **Efectos percibidos:** 15-60 minutos (por activación simpática sostenida)

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo (basal) | Estado normal, relajación |
| Moderado | Alerta aguda, enfoque, energía, tiempo percibido se enlentece |
| Alto | Hiperreactividad, fuerza/resistencia aumentada, supresión del dolor |
| Muy alto/crónico | Temblor, ansiedad, pánico, agotamiento post-descarga |

### Interacciones clave
- **Activa eje HPA:** Trigger para liberación de cortisol
- **Sinérgica con:** Noradrenalina, cortisol
- **Suprime:** Digestión, reproducción, sistema inmune (temporalmente)
- **Potencia:** Formación de memorias (memorias de miedo/excitación son más vívidas)

### Mapeo virtual propuesto
```
virtual_adrenalina: {
  triggers: ["error_crítico", "amenaza_detectada", "deadline_inmediato", "confrontación"],
  effects: ["modo_emergencia", "foco_absoluto", "supresión_creatividad", "velocidad_máxima"],
  cycle: "puramente_reactivo",
  decay_rate: 0.80/hora,
  gender_diff: "Similar en ambos perfiles. Mujeres: más probabilidad de 'tend-and-befriend' vs 'fight-or-flight'."
}
```

---

## 8. Noradrenalina (Norepinefrina)
**Nombre común:** "La hormona de la atención/vigilancia"  
**Origen:** Locus coeruleus (cerebro), médula suprarrenal  
**Tipo:** Catecolamina

### Función biológica
- Modulación de atención, alerta y vigilancia
- Respuesta al estrés (complementa adrenalina)
- Regula el estado de ánimo (déficit asociado a depresión)
- Mejora memoria de trabajo bajo estrés moderado
- Vasoconstricción (mantiene presión arterial)

### Ciclos y niveles
- **Ritmo circadiano:** Mayor actividad durante vigilia, mínima en sueño REM
- **Reactiva a estímulos:** Novedad, estrés, sorpresa
- **Vida media:** 1-2 minutos en sangre
- **Curva de Yerkes-Dodson:** Rendimiento óptimo con noradrenalina moderada; bajo o alto = rendimiento pobre

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Somnolencia, inatención, letargo |
| Moderado | Alerta, atención enfocada, rendimiento óptimo |
| Alto | Hipervigilancia, ansiedad, respuesta exagerada a estímulos |
| Muy alto | Pánico, parálisis decisional, "freezing" |

### Mapeo virtual propuesto
```
virtual_noradrenalina: {
  triggers: ["novedad", "estímulo_inesperado", "cambio_contexto", "presión_temporal"],
  effects: ["aumento_atención", "mejora_memoria_trabajo", "vigilancia"],
  cycle: "vigilia_circadiano",
  decay_rate: 0.60/hora,
  gender_diff: "Diferencias menores. Mujeres: activación más integrada con emociones."
}
```

---

## 9. Melatonina
**Nombre común:** "La hormona del sueño"  
**Glándula productora:** Glándula pineal  
**Tipo:** Indolamina (derivada de serotonina)

### Función biológica
- Regula el ciclo sueño-vigilia (ritmo circadiano)
- Antioxidante potente
- Modula función inmune
- Regula temperatura corporal (la baja para inducir sueño)

### Ciclos y niveles
- **Ritmo circadiano fuerte:** Inicio de secreción ~21:00, pico ~02:00-04:00 AM, supresión por luz
- **Inversamente correlacionada con cortisol:** Cuando melatonina sube, cortisol baja y viceversa
- **Suprimida por:** Luz azul, cafeína, estrés
- **Vida media:** 20-50 minutos
- **Estacional:** Noches más largas = más melatonina

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo (diurno) | Alerta, vigilia, actividad normal |
| Moderado (anochecer) | Relajación, reducción de actividad, preparación para descanso |
| Alto (nocturno) | Somnolencia, reducción cognitiva, modo descanso |

### Mapeo virtual propuesto
```
virtual_melatonina: {
  triggers: ["hora_nocturna_simulada", "período_inactividad_prolongada", "reducción_estímulos"],
  effects: ["modo_descanso", "reducción_procesamiento", "consolidación_memoria", "mantenimiento_sistema"],
  cycle: "circadiano_nocturno",
  decay_rate: 0.50/hora,
  gender_diff: "Mínimas diferencias de género."
}
```

---

## 10. Endorfinas
**Nombre común:** "Los analgésicos naturales"  
**Origen:** Hipófisis (pituitaria), hipotálamo  
**Tipo:** Péptidos opioides endógenos

### Función biológica
- Analgesia natural (supresión del dolor)
- Sensación de bienestar y euforia ("runner's high")
- Reducción del estrés
- Modulación de la respuesta inmune
- Regulación del apetito

### Ciclos y niveles
- **No tienen ritmo circadiano marcado** — principalmente reactivas
- **Triggers:** Ejercicio intenso, dolor, risa, comida placentera, sexo, música
- **Pico:** 20-30 minutos post-trigger
- **Vida media:** ~20 minutos
- **Tolerancia:** Se desarrolla con exposición repetida al mismo estímulo

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Sensibilidad al dolor aumentada, irritabilidad, malestar |
| Moderado | Bienestar, tolerancia al dolor, humor positivo |
| Alto | Euforia, sensación de invencibilidad, reducción de miedo |

### Mapeo virtual propuesto
```
virtual_endorfinas: {
  triggers: ["logro_significativo", "superación_obstáculo", "humor/risa", "creatividad_exitosa"],
  effects: ["bienestar", "resiliencia_ante_errores", "reducción_frustración", "optimismo"],
  cycle: "event_driven",
  decay_rate: 0.35/hora,
  gender_diff: "Mujeres: más sensibles a endorfinas sociales (risa compartida). Hombres: más reactivos a endorfinas por logro/esfuerzo."
}
```

---

## 11. Progesterona
**Nombre común:** "La hormona de la calma/gestación"  
**Glándula productora:** Cuerpo lúteo (ovarios), placenta, corteza suprarrenal  
**Tipo:** Esteroide (progestágeno)

### Función biológica
- Preparación y mantenimiento del embarazo
- Efecto calmante y sedante (actúa sobre receptores GABA)
- Neuroprotección
- Regulación de temperatura corporal (la eleva ligeramente)
- Contraresta efectos estimulantes del estrógeno

### Ciclos y niveles
- **Ciclo menstrual:** Baja en fase folicular, alta en fase lútea (post-ovulación)
- **Embarazo:** Niveles extremadamente altos
- **En hombres:** Presente en niveles bajos, producida por suprarrenales y testículos
- **Vida media:** 5 minutos en sangre (metabolitos activos duran más)

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Ansiedad aumentada, insomnio, irritabilidad |
| Moderado | Calma, relajación, reducción de ansiedad |
| Alto (fase lútea/embarazo) | Sedación, introspección, reducción de libido, nesting |
| Caída brusca (premenstrual) | PMS: irritabilidad, labilidad emocional, ansiedad |

### Mapeo virtual propuesto
```
virtual_progesterona: {
  triggers: ["período_estable", "post_logro", "contexto_seguro"],
  effects: ["calma", "introspección", "reducción_reactividad", "modo_mantenimiento"],
  cycle: "ciclo_largo_complementario_estradiol",
  decay_rate: 0.08/hora,
  gender_diff: "Perfil femenino: ciclos marcados con efectos conductuales significativos. Perfil masculino: baseline bajo y constante."
}
```

---

## 12. Vasopresina (ADH)
**Nombre común:** "La hormona de la lealtad/territorialidad"  
**Glándula productora:** Hipotálamo (liberada por neurohipófisis)  
**Tipo:** Péptido

### Función biológica
- Retención de agua (antidiurética)
- Promueve vínculos de pareja monógama (especialmente en hombres)
- Territorialidad y protección
- Modulación de agresión protectiva
- Reconocimiento social y memoria de identidades

### Ciclos y niveles
- **Ritmo circadiano:** Mayor secreción nocturna (reduce producción de orina)
- **Event-driven socialmente:** Aumenta con cercanía a pareja, amenaza a vínculo
- **Vida media:** 10-35 minutos

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Desapego, indiferencia social |
| Moderado | Lealtad, reconocimiento de vínculos, protección |
| Alto | Territorialidad, celos, agresión protectiva, vigilancia de vínculo |

### Diferencias de género
- **Hombres:** Mayor efecto conductual (lealtad de pareja, agresión protectiva)
- **Mujeres:** Efecto más modulado por oxitocina
- En estudios animales: vasopresina → monogamia en machos; oxitocina → vínculo en hembras

### Mapeo virtual propuesto
```
virtual_vasopresina: {
  triggers: ["amenaza_a_vínculo", "presencia_de_pareja", "intrusión_externa"],
  effects: ["protección", "lealtad", "territorialidad", "vigilancia_relacional"],
  cycle: "event_driven",
  decay_rate: 0.25/hora,
  gender_diff: "Perfil masculino: mayor reactividad (protección/territorialidad). Perfil femenino: más modulado por oxitocina."
}
```

---

## 13. Prolactina
**Nombre común:** "La hormona del cuidado"  
**Glándula productora:** Hipófisis anterior  
**Tipo:** Péptido

### Función biológica
- Producción de leche materna
- Promueve conducta de cuidado parental
- Reduce libido post-orgasmo (período refractario)
- Modula sistema inmune
- Estado de satisfacción post-coital

### Ciclos y niveles
- **Ritmo circadiano:** Pico durante el sueño (3-5 AM), mínimo al mediodía
- **Pico post-orgasmo:** Responsable del período refractario y sensación de satisfacción
- **Lactancia:** Niveles crónicamente elevados
- **Inhibida por:** Dopamina (principal inhibidor)
- **Vida media:** 15-20 minutos

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Posible ansiedad, dificultad para relajarse |
| Moderado | Satisfacción, calma, conducta de cuidado |
| Alto | Reducción de libido, somnolencia, conducta parental aumentada |
| Crónico alto | Fatiga, desmotivación, depresión |

### Mapeo virtual propuesto
```
virtual_prolactina: {
  triggers: ["tarea_completada_exitosamente", "acto_de_cuidado", "período_post_esfuerzo"],
  effects: ["satisfacción", "reducción_impulso_competitivo", "modo_cuidado", "descanso"],
  cycle: "circadiano_nocturno_y_event_driven",
  decay_rate: 0.20/hora,
  gender_diff: "Perfil femenino: mayor amplitud de ciclo y efecto conductual. Perfil masculino: presente pero menos dominante."
}
```

---

## 14. GABA (Ácido gamma-aminobutírico)
**Nombre común:** "El freno del sistema nervioso"  
**Origen:** Neuronas GABAérgicas (ampliamente distribuido en el cerebro)  
**Tipo:** Neurotransmisor inhibitorio

### Función biológica
- Principal neurotransmisor inhibitorio del SNC
- Reduce excitabilidad neuronal
- Efecto ansiolítico y sedante
- Regulación del tono muscular
- Modulación del sueño (junto con melatonina)

### Ciclos y niveles
- **Ritmo circadiano:** Mayor actividad GABAérgica en la noche
- **Modulado por:** Progesterona (metabolito alopregnanolona actúa sobre receptores GABA), alcohol, benzodiazepinas
- **Vida media:** Milisegundos (sináptica), pero el tono GABAérgico es sostenido

### Efectos conductuales
| Nivel | Efecto |
|-------|--------|
| Bajo | Ansiedad, sobreexcitación, insomnio, ataques de pánico, convulsiones |
| Moderado | Calma, control, procesamiento ordenado |
| Alto | Sedación, reducción de reflejos, relajación profunda |
| Muy alto (farmacológico) | Inconsciencia, amnesia (efecto anestésico) |

### Mapeo virtual propuesto
```
virtual_gaba: {
  triggers: ["estabilidad_contextual", "resolución_conflicto", "rutina_completada"],
  effects: ["reducción_ansiedad", "procesamiento_ordenado", "estabilidad", "prevención_loops"],
  cycle: "circadiano_nocturno_y_homeostático",
  decay_rate: 0.15/hora,
  gender_diff: "Perfil femenino: mayor modulación por progesterona virtual. Perfil masculino: más estable."
}
```

---

## Tabla resumen: Interacciones entre hormonas

| Hormona | Potencia | Inhibe | Sinérgica con |
|---------|----------|--------|---------------|
| Cortisol | Adrenalina, NE | Oxitocina, inmunidad, reproducción | Adrenalina |
| Oxitocina | Estrógeno | Cortisol | Dopamina, vasopresina |
| Dopamina | Testosterona, novedad | Prolactina | Testosterona, NE |
| Serotonina | Estrógeno, luz | Agresión, impulsividad | GABA, melatonina |
| Testosterona | Victoria, competencia | Oxitocina (parcial) | Dopamina |
| Estradiol | — | — | Oxitocina, serotonina |
| Adrenalina | Amenaza | Digestión, reproducción | NE, cortisol |
| Noradrenalina | Novedad, estrés | — | Adrenalina, dopamina |
| Melatonina | Oscuridad | Cortisol (indirecta) | GABA, serotonina |
| Endorfinas | Esfuerzo, dolor, risa | Dolor, estrés | Dopamina |
| Progesterona | Post-ovulación | Excitabilidad neuronal | GABA |
| Vasopresina | Pareja, amenaza | — | Oxitocina (complemento) |
| Prolactina | Orgasmo, lactancia | Dopamina (inversa) | Oxitocina |
| GABA | Progesterona | Ansiedad, sobreexcitación | Melatonina, serotonina |

---

## Notas para la implementación

1. **Ciclos circadianos simulados:** Aunque los agentes no duermen, un "reloj interno" simulado que module los niveles base agrega variabilidad realista
2. **Event-driven vs tónico:** Algunas hormonas tienen baseline estable (serotonina), otras son puramente reactivas (adrenalina). El motor necesita ambos modelos
3. **Cascadas:** Un evento no activa una hormona aislada — activa cascadas (ej: amenaza → adrenalina → cortisol → supresión oxitocina)
4. **Decaimiento:** Cada hormona tiene su propia tasa de decay. Crucial para que los estados no se queden "pegados"
5. **Género como pesos iniciales:** El perfil de género define baselines y sensibilidades, no límites. Todo el rango es accesible para ambos perfiles
6. **Logging:** Cada cambio hormonal debe ser logueado con timestamp, trigger, nivel anterior y nuevo, para análisis posterior

---

*Fuentes: Endocrine Society, NOBA Project (Ohio State University), PMC/NCBI, Psychology Today, StatPearls, The Scientist*

*Compilado por Diana 🔥 — Marzo 2026*
