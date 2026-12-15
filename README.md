# Evaluación Integral — Fundamentos de Machine Learning (ISIL)

Repositorio académico del trabajo final correspondiente al curso de **Fundamentos de Machine Learning**, centrado en el diseño de un brochure promocional para un simposio internacional basado en análisis bibliométrico en **SCOPUS**.

* **Estudiante:** Mauricio Rojas Arias
* **Docente:** Dr. Jesús Alvarado
* **Institución:** ISIL — Instituto San Ignacio de Loyola
* **Temática:** Diagnóstico del Alzheimer mediante Aprendizaje Profundo en Imágenes Médicas (*Deep Learning for Medical Imaging in Alzheimer's Diagnosis*)

---

## 1. Configuración de Búsqueda (SCOPUS)

La recopilación bibliográfica se realizó en la base de datos **SCOPUS** utilizando exactamente las siguientes tres palabras clave (*keywords*):

* `"deep learning"`
* `"medical imaging"`
* `"alzheimer"`

### Base de datos exportada
* **Archivo:** `scopus_resultados.csv`
* **Enlace directo (GitHub Raw para Google Colab):**
  ```text
  https://raw.githubusercontent.com/chunchope/evaluacion-integral-ml-isil/refs/heads/main/scopus_resultados.csv
  ```

---

## 2. Artículos Seleccionados por Impacto (Mayor número de citas)

A partir de los resultados obtenidos en SCOPUS, se seleccionaron los 3 artículos con mayor impacto bibliográfico disponibles en este repositorio:

1. **`Articulo_1_Kumar_2023_AI_Disease_Diagnosis.pdf`**
   * *Título:* Artificial intelligence in disease diagnosis: a systematic literature review, synthesizing framework and future research agenda (2023).
   * *Autores:* Kumar Y., Koul A., Singla R., Ijaz M. F.

2. **`Articulo_2_Kora_2022_Transfer_Learning_Medical_Image.pdf`**
   * *Título:* Transfer learning techniques for medical image analysis: A review (2022).
   * *Autores:* Kora P., Ooi C. P., Faust O., Raghavendra U., Gudigar A., Chan W. Y., Meenakshi K., Swaraja K., Pławiak P., Rajendra Acharya U.

3. **`Articulo_3_Li_2024_Multimodal_Medical_Image_Fusion.pdf`**
   * *Título:* A review of deep learning-based information fusion techniques for multimodal medical image classification (2024).
   * *Autores:* Li Y., El Habib Daho M., Conze P.-H., Zeghlache R., Le Boité H., Tadayoni R., Cochener B., Lamard M., Quellec G.

---

## 3. Expositores Seleccionados (Mayor Índice *h* en SCOPUS)

De los autores pertenecientes a los 3 artículos anteriores, se seleccionaron como ponentes magistrales a los investigadores con mayor índice *h* en SCOPUS:

| Expositor | Institución | Índice *h* (SCOPUS) | Ponencia Asignada |
| :--- | :--- | :---: | :--- |
| **Prof. U. Rajendra Acharya** | University of Southern Queensland (Australia) / Kumamoto University (Japón) | **150** | *Transfer Learning aplicado al análisis de imágenes médicas: avances y desafíos clínicos* |
| **Prof. Ramin Tadayoni** | Université Paris Cité / Hospital Lariboisière (Francia) | **63** | *Fusión multimodal de imágenes médicas con Deep Learning: del algoritmo al diagnóstico clínico* |
| **Dr. Muhammad Fazal Ijaz** | Torrens University Australia (Australia) | **50** | *Inteligencia Artificial en el diagnóstico de enfermedades: marcos de integración y agenda futura* |
