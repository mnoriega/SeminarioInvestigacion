# Modelos predictivos de inasistencia a citas médicas (No-Show) con Machine Learning para la optimización de agendas en instituciones de salud de Perú

Tesis de Magíster en Ingeniería de Sistemas e Informática con mención en Inteligencia Artificial.
Universidad Nacional Mayor de San Marcos (UNMSM), Facultad de Sistemas e Informática, Unidad de Posgrado. Lima, Perú, 2026.

- **Autor:** Moisés [APELLIDOS]
- **Asesor:** [NOMBRE DEL ASESOR]
- **Estado:** diseño y revisión de evidencia completos; **resultados empíricos pendientes** (ver [Estado del proyecto](#estado-del-proyecto)).

---

## Resumen

La inasistencia a citas programadas (no-show) reduce la utilización de la capacidad instalada y prolonga la espera de otros pacientes. En Perú, la evidencia disponible es descriptiva en consulta externa presencial y predictiva en telemedicina, y no se ha identificado un estudio que conecte un modelo predictivo con una intervención controlada sobre la agenda.

Esta tesis desarrolla, valida y evalúa operativamente un sistema predictivo de inasistencia basado en aprendizaje automático y una política de agenda derivada de sus predicciones, en el marco normativo y operativo de las instituciones de salud de Perú. La investigación es cuantitativa y aplicada, con una escalera de evaluación que va de la simulación retrospectiva a la validación prospectiva silenciosa y al piloto controlado.

**Palabras clave:** no-show, inasistencia a citas, aprendizaje automático, programación de citas, calibración, equidad algorítmica, salud digital, Perú.

---

## Problema, objetivos e hipótesis

**Objetivo general.** Desarrollar, validar y evaluar operativamente un sistema predictivo de inasistencia a citas ambulatorias basado en aprendizaje automático, y una política de agenda derivada de sus predicciones, en el marco normativo y operativo de las instituciones de salud de Perú.

**Objetivos específicos**

| N.° | Objetivo |
|---|---|
| OE1 | Caracterizar el desenlace de inasistencia y su prevalencia bajo una definición operativa que distinga el no-show de la cancelación tardía. |
| OE2 | Comparar familias de modelos (regresión logística regularizada, gradient boosting y red neuronal multicapa) bajo validación temporal de origen móvil. |
| OE3 | Evaluar el efecto del tratamiento del desbalance de clases sobre la calibración y la utilidad de decisión. |
| OE4 | Auditar la equidad del modelo y de la política de agenda por edad, sexo y jurisdicción. |
| OE5 | Diseñar y simular una política de agenda con recordatorios escalonados, sobreprogramación controlada y lista de espera dinámica. |
| OE6 | Estimar el efecto de la política en un piloto controlado y documentar las condiciones de replicabilidad en instituciones públicas. |

**Hipótesis general.** Un sistema predictivo validado temporalmente y con probabilidades calibradas, acoplado a una política de agenda con barreras de equidad, reduce la tasa de inasistencia y mejora la utilización efectiva de los cupos respecto de la práctica vigente, sin deteriorar la equidad del acceso.

Las hipótesis específicas H1 a H7 y sus criterios numéricos de aceptación están en el Capítulo I del documento de tesis. Ejemplo: la meta de H5 es una reducción relativa de la inasistencia de al menos 10 %.

---

## Metodología

- **Enfoque y tipo:** cuantitativo, aplicado, de nivel predictivo y evaluativo.
- **Diseño en tres fases (escalera de evidencia):**
  - **Fase A:** simulación retrospectiva sobre la agenda histórica.
  - **Fase B:** validación prospectiva silenciosa, sin que el personal vea las alertas.
  - **Fase C:** piloto controlado, aleatorizado o escalonado por conglomerados.
- **Modelado:** regresión logística regularizada, gradient boosting y red neuronal multicapa, con validación de origen móvil, partición por paciente y bloque final de prueba intocable.
- **Métricas:** PR-AUC y ROC-AUC, calibración (pendiente, intercepto y puntuación de Brier), beneficio neto por curvas de decisión y equidad por subgrupos.
- **Explicabilidad:** valores de Shapley, contrastados con explicaciones locales.
- **Reporte y calidad:** TRIPOD+AI y PROBAST+AI.

> Nota sobre las metas de rendimiento: con prevalencia baja, la precisión tiene un techo bajo aunque el modelo discrimine bien. Por eso las metas conjuntas de recall y precisión se tratan como supuestos por confirmar con la prevalencia real de la institución.

---

## Arquitectura

Diseño conceptual del sistema (el detalle está en el Capítulo IV de la tesis). La pila propuesta para la institución de referencia es BigQuery, Vertex AI y Cloud Run, pero el diseño es independiente del proveedor.

```mermaid
flowchart LR
    A["Fuentes<br/>agenda, HIS/HCE,<br/>aseguramiento, contact center"] --> B["Capa cruda"]
    B --> C["Capa curada<br/>(pseudonimizada)"]
    C --> D["Capa de variables<br/>(almacén de variables)"]
    D --> E["Modelo y puntuación<br/>por lotes T-72 h / T-24 h"]
    E --> F["Agenda y contact center<br/>decisión humana + bitácora"]
    F -.-> G["Monitoreo: deriva,<br/>calibración y equidad"]
    G -.-> E
```

---

## Estructura de la tesis

Sigue la plantilla de la UNMSM.

| Sección | Contenido |
|---|---|
| Preliminares | Carátula, dedicatoria, agradecimientos, índices, resumen y abstract |
| **Capítulo I. Introducción** | Situación problemática, formulación, justificación, objetivos, hipótesis |
| **Capítulo II. Marco teórico** | Antecedentes, bases teóricas, marco conceptual |
| **Capítulo III. Metodología** | Tipo y diseño, variables, operacionalización, matriz de consistencia, población, muestra, técnicas, análisis |
| **Capítulo IV. Desarrollo** | Diseño, validación del diseño, implementación, evaluación |
| **Capítulo V. Resultados y discusión** | Resultados, prueba de hipótesis, discusión y limitaciones |
| Cierre | Conclusiones, recomendaciones, referencias bibliográficas |
| Anexos | A: matriz de estudios · B: pseudocódigo de fuga y partición temporal · C: validación y modelado · D: política de agenda · E: cronograma y registro de supuestos |

---

## Estructura sugerida del repositorio

```text
.
├── README.md
├── docs/
│   ├── tesis/            # documento de tesis (.docx / .pdf)
│   ├── presentacion/     # diapositivas (.pptx)
│   └── referencias/      # Referencias_Tesis_NoShow_Enlaces.xlsx
├── notebooks/            # exploración y análisis
├── src/                  # código del pipeline y del modelo
├── data/
│   └── README.md         # describe los datos; no se versionan datos reales
├── LICENSE
└── .gitignore
```

> **Importante:** no subas datos de pacientes, ni siquiera pseudonimizados, ni PDF de artículos con derechos de autor. Agrega `data/` y `*.pdf` de referencias a `.gitignore`. Los datos de salud están sujetos a la Ley N.° 29733 y su reglamento.

---

## Estado del proyecto

| Componente | Estado |
|---|---|
| Revisión sistemática previa (PRISMA 2020) y anteproyecto | Completo |
| Diseño del sistema, protocolo y arquitectura | Completo |
| Documento de tesis sobre la plantilla UNMSM | Completo (con marcadores) |
| Prevalencia y volumen de citas de la institución | [DATO FALTANTE] |
| Entrenamiento y comparación de modelos | Pendiente |
| Auditoría de equidad | Pendiente |
| Simulación retrospectiva de la agenda | Pendiente |
| Piloto controlado | Pendiente |

Los resultados empíricos figuran como `[X]` en el Capítulo V y en las conclusiones. No se han estimado ni inventado cifras.

---

## Marco normativo (Perú)

Citado por número y fecha; los textos vigentes deben confirmarse en el diario oficial El Peruano.

- Ley N.° 29733, Ley de Protección de Datos Personales (3 de julio de 2011).
- Decreto Supremo N.° 016-2024-JUS, nuevo reglamento de la Ley N.° 29733 (30 de noviembre de 2024).
- Ley N.° 30024, Registro Nacional de Historias Clínicas Electrónicas (RENHICE), y su Ley N.° 31750 modificatoria (24 de mayo de 2023).
- Decreto Supremo N.° 009-2017-SA y su modificatoria, Decreto Supremo N.° 020-2025-SA.
- Resolución Ministerial N.° 214-2018/MINSA y Directiva Administrativa N.° 266-MINSA/2019/OGTI (interoperabilidad).

---

## Referencias bibliográficas

Formato APA 7.ª edición.

Ajzen, I. (1991). The theory of planned behavior. *Organizational Behavior and Human Decision Processes, 50*(2), 179–211. https://doi.org/10.1016/0749-5978(91)90020-T

Ala, A., & Chen, F. (2022). Appointment scheduling problem in complexity systems of the healthcare services: A comprehensive review. *Journal of Healthcare Engineering, 2022*, Artículo 5819813. https://doi.org/10.1155/2022/5819813

Alabdulkarim, Y., Almukaynizi, M., Alameer, A., Makanati, B., Althumairy, R., & Almaslukh, A. (2022). Predicting no-shows for dental appointments. *PeerJ Computer Science, 8*, Artículo e1147. https://doi.org/10.7717/peerj-cs.1147

Andersen, R. M. (1995). Revisiting the behavioral model and access to medical care: Does it matter? *Journal of Health and Social Behavior, 36*(1), 1–10. https://doi.org/10.2307/2137284

Brier, G. W. (1950). Verification of forecasts expressed in terms of probability. *Monthly Weather Review, 78*(1), 1–3. https://doi.org/10.1175/1520-0493(1950)078<0001:VOFEIT>2.0.CO;2

Campbell, M., McKenzie, J. E., Sowden, A., Katikireddi, S. V., Brennan, S. E., Ellis, S., Hartmann-Boyce, J., Ryan, R., Shepperd, S., Thomas, J., Welch, V., & Thomson, H. (2020). Synthesis without meta-analysis (SWiM) in systematic reviews: Reporting guideline. *BMJ, 368*, Artículo l6890. https://doi.org/10.1136/bmj.l6890

Chawla, N. V., Bowyer, K. W., Hall, L. O., & Kegelmeyer, W. P. (2002). SMOTE: Synthetic minority over-sampling technique. *Journal of Artificial Intelligence Research, 16*, 321–357. https://doi.org/10.1613/jair.953

Chen, T., & Guestrin, C. (2016). XGBoost: A scalable tree boosting system. En *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (pp. 785–794). ACM. https://doi.org/10.1145/2939672.2939785

Collins, G. S., Moons, K. G. M., Dhiman, P., Riley, R. D., Beam, A. L., Van Calster, B., et al. (2024). TRIPOD+AI statement: Updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ, 385*, Artículo e078378. https://doi.org/10.1136/bmj-2023-078378

Deina, C., Fogliatto, F. S., da Silveira, G. J. C., & Anzanello, M. J. (2024). Decision analysis framework for predicting no-shows to appointments using machine learning algorithms. *BMC Health Services Research, 24*, Artículo 37. https://doi.org/10.1186/s12913-023-10418-6

Díaz-Vélez, C., Benites-Zapata, V. A., Peña-Sánchez, E. R., Apolaya-Segura, M., & Urrunaga-Pastor, D. (2019). Factores asociados a deserción en consulta externa en hospital del Seguro Social del Perú. *Revista Médica del Instituto Mexicano del Seguro Social, 57*(5), 307–313.

Dunstan, J., Villena, F., Hoyos, J. P., Riquelme, V., Royer, M., Ramírez, H., & Peypouquet, J. (2023). Predicting no-show appointments in a pediatric hospital in Chile using machine learning. *Health Care Management Science, 26*(2), 313–329. https://doi.org/10.1007/s10729-022-09626-z

Gama, J., Žliobaitė, I., Bifet, A., Pechenizkiy, M., & Bouchachia, A. (2014). A survey on concept drift adaptation. *ACM Computing Surveys, 46*(4), 1–37. https://doi.org/10.1145/2523813

Grinsztajn, L., Oyallon, E., & Varoquaux, G. (2022). *Why do tree-based models still outperform deep learning on tabular data?* arXiv. https://arxiv.org/abs/2207.08815

Han, Y., Johnson, M. E., Shan, X., & Khasawneh, M. (2024). A multi-appointment patient scheduling system with machine learning and optimization. *Decision Analytics Journal, 10*, Artículo 100392. https://doi.org/10.1016/j.dajour.2023.100392

Hathaway, Q. A., Yanamala, N., Narumanchi, T., & Narumanchi, J. (2025). Bringing precision to pediatric care: Explainable AI in predicting no-show trends before and during the COVID-19 pandemic. *Bioengineering, 12*(3), Artículo 227. https://doi.org/10.3390/bioengineering12030227

Hemming, K., Haines, T. P., Chilton, P. J., Girling, A. J., & Lilford, R. J. (2015). The stepped wedge cluster randomised trial: Rationale, design, analysis, and reporting. *BMJ, 350*, Artículo h391. https://doi.org/10.1136/bmj.h391

Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*(9), Artículo 100804. https://doi.org/10.1016/j.patter.2023.100804

Knight, D. R. T., Aakre, C. A., Anstine, C. V., Munipalli, B., Biazar, P., Mitri, G., Valery, J. R., Brigham, T., Niazi, S. K., Perlman, A. I., Halamka, J. D., & Abu Dabrh, A. M. (2023). Artificial intelligence for patient scheduling in the real-world health care setting: A metanarrative review. *Health Policy and Technology, 12*(4), Artículo 100824. https://doi.org/10.1016/j.hlpt.2023.100824

Liu, D., Shin, W.-Y., Sprecher, E., Conroy, K., Santiago, O., Wachtel, G., & Santillana, M. (2022). Machine learning approaches to predicting no-shows in pediatric medical appointment. *npj Digital Medicine, 5*, Artículo 50. https://doi.org/10.1038/s41746-022-00594-w

Lundberg, S., & Lee, S.-I. (2017). *A unified approach to interpreting model predictions*. arXiv. https://arxiv.org/abs/1705.07874

Mason, J. A., Friedman, E. E., Rojas, J. C., & Ridgway, J. P. (2023). No-show prediction model performance among people with HIV: External validation study. *Journal of Medical Internet Research, 25*, Artículo e43277. https://doi.org/10.2196/43277

McMahon, M., Kluckert, J., Donati, O. F., Perez Gonzalez, N. A., Kinkead, L., Blüthgen, C., Hötker, A., Frauenfelder, T., & Krauthammer, M. (2026). From prediction to practice: Machine learning models and real-world interventions for magnetic resonance imaging appointment no-shows in a hospital setting. *JAMIA Open, 9*(4), Artículo ooag151. https://doi.org/10.1093/jamiaopen/ooag151

Moons, K. G. M., Damen, J. A. A., Kaul, T., Hooft, L., Andaur Navarro, C., Dhiman, P., Beam, A. L., Van Calster, B., Celi, L. A., Denaxas, S., Denniston, A. K., Ghassemi, M., Heinze, G., Kengne, A. P., Maier-Hein, L., Liu, X., Logullo, P., McCradden, M. D., Liu, N., . . . van Smeden, M. (2025). PROBAST+AI: An updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. *BMJ, 388*, Artículo e082505. https://doi.org/10.1136/bmj-2024-082505

Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. *Science, 366*(6464), 447–453. https://doi.org/10.1126/science.aax2342

Ocampo Osorio, F., Pedroza Gomez, S., Rebellón Sanchez, D. E., Ramirez Fernandez, R., Tabares-Soto, R., Bravo-Ortíz, M. A., & Cruz Suarez, G. A. (2025). Predicting no-shows at outpatient appointments in internal medicine using machine learning models. *PeerJ Computer Science, 11*, Artículo e2762. https://doi.org/10.7717/peerj-cs.2762

Oikonomidi, T., Norman, G., McGarrigle, L., Stokes, J., van der Veer, S. N., & Dowding, D. (2023). Predictive model-based interventions to reduce outpatient no-shows: A rapid systematic review. *Journal of the American Medical Informatics Association, 30*(3), 559–569. https://doi.org/10.1093/jamia/ocac242

Page, M. J., McKenzie, J. E., Bossuyt, P. M., Boutron, I., Hoffmann, T. C., Mulrow, C. D., Shamseer, L., Tetzlaff, J. M., Akl, E. A., Brennan, S. E., Chou, R., Glanville, J., Grimshaw, J. M., Hróbjartsson, A., Lalu, M. M., Li, T., Loder, E. W., Mayo-Wilson, E., McDonald, S., . . . Moher, D. (2021). The PRISMA 2020 statement: An updated guideline for reporting systematic reviews. *BMJ, 372*, Artículo n71. https://doi.org/10.1136/bmj.n71

Rafique, D., Liu, X., Gong, B., Belsito, L., McCradden, M. D., Mazwi, M. L., Lee, W., Ohanlon, G., Tsang, K., Shroff, M., Ertl-Wagner, B., & Khalvati, F. (2025). Predicting pediatric diagnostic imaging patient no-show and extended wait-times using LLMs, regression, and tree based models. *Frontiers in Artificial Intelligence, 8*, Artículo 1652397. https://doi.org/10.3389/frai.2025.1652397

Rajkomar, A., Hardt, M., Howell, M. D., Corrado, G., & Chin, M. H. (2018). Ensuring fairness in machine learning to advance health equity. *Annals of Internal Medicine, 169*(12), 866–872. https://doi.org/10.7326/M18-1990

Reategui-Rivera, C. M., Cui, W., Escobar-Agreda, S., Rojas-Mezarina, L., & Finkelstein, J. (2025). Machine learning-based prediction of no-show telemedicine encounters. *Telemedicine Reports, 6*(1), 109–119. https://doi.org/10.1089/tmr.2025.0009

Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why should I trust you?": Explaining the predictions of any classifier. En *Proceedings of the 22nd ACM SIGKDD International Conference on Knowledge Discovery and Data Mining* (pp. 1135–1144). ACM. https://doi.org/10.1145/2939672.2939778

Riley, R. D., Ensor, J., Snell, K. I. E., Harrell, F. E., Jr., Martin, G. P., Reitsma, J. B., Moons, K. G. M., Collins, G., & van Smeden, M. (2020). Calculating the sample size required for developing a clinical prediction model. *BMJ, 368*, Artículo m441. https://doi.org/10.1136/bmj.m441

Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. *PLoS ONE, 10*(3), Artículo e0118432. https://doi.org/10.1371/journal.pone.0118432

Salazar, L. H. A., Parreira, W. D., Fernandes, A. M. da R., & Leithardt, V. R. Q. (2022). No-show in medical appointments with machine learning techniques: A systematic literature review. *Information, 13*(11), Artículo 507. https://doi.org/10.3390/info13110507

Samorani, M., Harris, S. L., Blount, L. G., Lu, H., & Santoro, M. A. (2022). Overbooked and overlooked: Machine learning and racial bias in medical appointment scheduling. *Manufacturing & Service Operations Management, 24*(6), 2825–2842. https://doi.org/10.1287/msom.2021.0999

Shour, A. R., Jones, G. L., Anguzu, R., Doi, S. A., & Onitilo, A. A. (2023). Development of an evidence-based model for predicting patient, provider, and appointment factors that influence no-shows in a rural healthcare system. *BMC Health Services Research, 23*, Artículo 989. https://doi.org/10.1186/s12913-023-09969-5

Sotudian, S., Afran, A., LeBedis, C. A., Rives, A. F., Paschalidis, I. C., & Fishman, M. D. C. (2022). Social determinants of health and the prediction of missed breast imaging appointments. *BMC Health Services Research, 22*, Artículo 1454. https://doi.org/10.1186/s12913-022-08784-8

Sterne, J. A. C., Hernán, M. A., Reeves, B. C., Savović, J., Berkman, N. D., Viswanathan, M., Henry, D., Altman, D. G., Ansari, M. T., Boutron, I., Carpenter, J. R., Chan, A.-W., Churchill, R., Deeks, J. J., Hróbjartsson, A., Kirkham, J., Jüni, P., Loke, Y. K., Pigott, T. D., . . . Higgins, J. P. T. (2016). ROBINS-I: A tool for assessing risk of bias in non-randomised studies of interventions. *BMJ, 355*, Artículo i4919. https://doi.org/10.1136/bmj.i4919

Sterne, J. A. C., Savović, J., Page, M. J., Elbers, R. G., Blencowe, N. S., Boutron, I., et al. (2019). RoB 2: A revised tool for assessing risk of bias in randomised trials. *BMJ, 366*, Artículo l4898. https://doi.org/10.1136/bmj.l4898

Steyerberg, E. W., & Harrell, F. E., Jr. (2016). Prediction models need appropriate internal, internal–external, and external validation. *Journal of Clinical Epidemiology, 69*, 245–247. https://doi.org/10.1016/j.jclinepi.2015.04.005

Tarabichi, Y., Higginbotham, J., Riley, N., Kaelber, D. C., & Watts, B. (2023). Reducing disparities in no show rates using predictive model-driven live appointment reminders for at-risk patients: A randomized controlled quality improvement initiative. *Journal of General Internal Medicine, 38*(13), 2921–2927. https://doi.org/10.1007/s11606-023-08209-0

Toffaha, K. M., Simsekler, M. C. E., Omar, M. A., & ElKebbi, I. (2025). Predicting patient no-shows using machine learning: A comprehensive review and future research agenda. *Intelligence-Based Medicine, 11*, Artículo 100229. https://doi.org/10.1016/j.ibmed.2025.100229

Toker, K., Ataş, K., Mayadağlı, A., Görmezoğlu, Z., Tuncay, I., & Kazancıoğlu, R. (2024). A solution to reduce the impact of patients' no-show behavior on hospital operating costs: Artificial intelligence-based appointment system. *Healthcare, 12*(21), Artículo 2161. https://doi.org/10.3390/healthcare12212161

Topuz, K., Urban, T. L., Russell, R. A., & Yildirim, M. B. (2024). Decision support system for appointment scheduling and overbooking under patient no-show behavior. *Annals of Operations Research, 342*(1), 845–873. https://doi.org/10.1007/s10479-023-05799-0

Tuan, W.-J., Yan, Y., Abou Al Ardat, B., Felix, T., & Chen, Q. (2025). Predicting missed appointments in primary care: A personalized machine learning approach. *The Annals of Family Medicine, 23*(4), 294–301. https://doi.org/10.1370/afm.240316

Valero-Bover, D., González, P., Carot-Sans, G., Cano, I., Saura, P., Otermin, P., Garcia, C., Gálvez, M., Lupiáñez-Villanueva, F., & Piera-Jiménez, J. (2022). Reducing non-attendance in outpatient appointments: Predictive model development, validation, and clinical assessment. *BMC Health Services Research, 22*, Artículo 451. https://doi.org/10.1186/s12913-022-07865-y

Van Calster, B., McLernon, D. J., van Smeden, M., Wynants, L., & Steyerberg, E. W. (2019). Calibration: The Achilles heel of predictive analytics. *BMC Medicine, 17*, Artículo 230. https://doi.org/10.1186/s12916-019-1466-7

van den Goorbergh, R., van Smeden, M., Timmerman, D., & Van Calster, B. (2022). The harm of class imbalance corrections for risk prediction models: Illustration and simulation using logistic regression. *Journal of the American Medical Informatics Association, 29*(9), 1525–1534. https://doi.org/10.1093/jamia/ocac093

Vickers, A. J., & Elkin, E. B. (2006). Decision curve analysis: A novel method for evaluating prediction models. *Medical Decision Making, 26*(6), 565–574. https://doi.org/10.1177/0272989X06295361

Wolff, R. F., Moons, K. G. M., Riley, R. D., Whiting, P. F., Westwood, M., Collins, G. S., Reitsma, J. B., Kleijnen, J., & Mallett, S. (2019). PROBAST: A tool to assess the risk of bias and applicability of prediction model studies. *Annals of Internal Medicine, 170*(1), 51–58. https://doi.org/10.7326/M18-1376

Yang, Y., Madanian, S., & Parry, D. (2024). Enhancing health equity by predicting missed appointments in health care: Machine learning study. *JMIR Medical Informatics, 12*, Artículo e48273. https://doi.org/10.2196/48273

---

## Licencia y uso

[ELEGIR LICENCIA]. Se recomienda una licencia para el código (por ejemplo MIT) y otra para el texto de la tesis (por ejemplo CC BY 4.0), según lo que permita la universidad.

## Cómo citar

[Apellidos, N.]. (2026). *Implementación de modelos predictivos de inasistencia a citas médicas (No-Show) basados en Machine Learning para la optimización de agendas en instituciones de salud de Perú* [Tesis de maestría, Universidad Nacional Mayor de San Marcos].
