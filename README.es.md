# Grifos mezcladores cerámicos de ajuste fino

[English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Versión 0.1.1 · 20 de diciembre de 2026 · Propuesta de investigación abierta (sin validación experimental)**

## 1. Objetivo

Investigar materiales y tratamientos superficiales para los discos deslizantes de estanqueidad y control de los cartuchos cerámicos de grifos monomando, con el fin de lograr un ajuste más fino, suave y reproducible del caudal de agua y de la temperatura. La propuesta central es estudiar la zirconia pulida (ZrO₂) con un recubrimiento de carbono tipo diamante (DLC), y compararla con alternativas pertinentes.

Un ajuste fino significa que un pequeño movimiento intencionado de la palanca produce una variación pequeña, predecible y reproducible del agua suministrada, sin adherencia, saltos bruscos ni deriva involuntaria. Una fuerza de accionamiento baja por sí sola no basta.

## 2. Estado del conocimiento e hipótesis

Ziegler et al. (2023) [1](REFERENCES.md#ref-1) estudiaron contactos de alúmina representativos de cartuchos de mezcladores a distintas temperaturas y con varios lubricantes. El resumen publicado indica un compromiso entre fricción y desgaste: un movimiento más fácil no implica mayor vida útil. Oerlikon Balzers (2022) [2](REFERENCES.md#ref-2) presentó el ta-C para discos cerámicos de estanqueidad de grifos; un folleto sin fecha del fabricante (documento HQ129EN, código 1905) describe su recubrimiento comercial ta-C BALINIT® MILUBIA para discos de grifos mezcladores y termostatos y afirma reducir el esfuerzo de accionamiento, desgaste y depósitos calcáreos [5](REFERENCES.md#ref-5). Son afirmaciones del proveedor, no una confirmación independiente.

El proyecto no reivindica la invención de los mezcladores con discos cerámicos deslizantes ni la aplicación de DLC a sus discos. La aportación propuesta es un programa de investigación comparativa sobre la resolución reproducible del ajuste y la hipótesis específica de zirconia recubierta de DLC frente a alternativas pertinentes. No se reivindican superioridad, novedad, libertad de operación en materia de patentes, certificación de seguridad ni prestaciones medidas; las fuentes no demuestran la eficacia de esta combinación.

| Candidato | Fundamento y cuestiones abiertas |
|---|---|
| A — Alúmina pulida (Al₂O₃), sin recubrir | Referencia: determinar la fricción, el desgaste y las fugas con lubricación adecuada. [1](REFERENCES.md#ref-1) |
| B — Zirconia pulida (ZrO₂), sin recubrir | Posible ventaja de tenacidad; evaluar envejecimiento en agua, acabado superficial, fricción, desgaste y coste del grado elegido. [6](REFERENCES.md#ref-6) [11](REFERENCES.md#ref-11) |
| C — Carburo de silicio (SiC), sin recubrir | Candidato por su resistencia al desgaste; evaluar fricción real, fabricabilidad, estanqueidad y coste. [7](REFERENCES.md#ref-7) |
| D — Alúmina + DLC | Separar el efecto del recubrimiento del cambio de sustrato cerámico. [2](REFERENCES.md#ref-2) [5](REFERENCES.md#ref-5) |
| E — Zirconia + DLC | Hipótesis principal: un recubrimiento compatible podría reducir el deslizamiento a saltos conservando la estanqueidad; investigar adherencia, residuos de desgaste, tensiones residuales y envejecimiento. |

El DLC constituye una familia de materiales. [8](REFERENCES.md#ref-8) Documentar composición (p. ej., ta-C), espesor, método de deposición, capa intermedia, superficie de contacto opuesta, grado del sustrato, rugosidad, planitud y tensiones residuales. Ensayar pares de discos recubiertos/no recubiertos bien definidos, sin generalizar a todas las combinaciones. Comparar estrategias de lubricación compatibles con agua potable en las mismas condiciones.

**H1:** Un par de discos de zirconia con DLC debidamente cualificado podría reducir la fricción de arranque y la diferencia entre resistencia inicial y en movimiento, permitiendo desplazamientos reproducibles de la palanca menores que con A.

**H2:** Una geometría de orificios y una transmisión de la palanca a los discos adecuadas podrían mejorar la resolución hidráulica con independencia del material.

**H3:** Toda mejora debe mantenerse tras desgaste representativo, exposición a la química del agua y periodos de inactividad, sin comprometer la estanqueidad, la estabilidad del ajuste ni la protección de la salud. Refutar una hipótesis es un resultado válido.

## 3. Materiales y resolución hidráulica

El par de materiales, el lubricante, la planitud, la precarga y las guías mecánicas determinan la fuerza y continuidad del movimiento. La geometría de los orificios de agua caliente y fría, la cinemática de la palanca, las holguras y las condiciones de alimentación determinan cómo cambia el caudal y la mezcla.

Antecedente técnico: la solicitud de patente británica publicada GB2108634A (Daniel Meylan, 1983) [9](REFERENCES.md#ref-9) describe discos cerámicos con orificios que interactúan y movimientos relativos de rotación y traslación para regular caudal y mezcla. Es una divulgación previa, no una evaluación de derechos de patente ni una prueba de prestaciones.

Registrar las coordenadas x (apertura) e y (mezcla) de la palanca, los caudales de entrada caliente Qh y frío Qc, y la temperatura de salida T. Caudal total Q = Qh + Qc. Para mezcla ideal estacionaria, propiedades comparables del agua y pérdidas térmicas despreciables, T ≈ (Qh·Th + Qc·Tc)/(Qh + Qc), si Q > 0. Medir la temperatura real de salida. Esta expresión simplificada se deriva de la conservación de masa y energía en régimen estacionario; no es un resultado medido ni un modelo de cartucho de terceros.

Cartografiar Q(x,y) y T(x,y) a presiones y temperaturas de entrada controladas. Examinar incrementos pequeños bidireccionales, sensibilidad local, acoplamiento entre ajustes, histéresis y movimiento involuntario. Diseñar los orificios y el mecanismo para lograr un control útil a caudales bajos y en el intervalo de temperaturas deseado, sin sacrificar el caudal máximo útil ni el cierre fiable.

## 4. Protocolo experimental propuesto

1. **Predefinir:** grados cerámicos, pares de contacto, lubricante, geometría, precarga, intervalos de presión y temperatura, dureza y química del agua, tolerancias, tiempos de reposo, ciclos de vida y márgenes de aceptación. Determinar el tamaño de muestra según la variabilidad piloto; utilizar varias muestras fabricadas independientemente y aleatorizar el orden de los ensayos. Documentar la incertidumbre instrumental.
2. **Preseleccionar materiales:** bajo presiones de contacto y velocidades de deslizamiento representativas, registrar fricción de arranque y en movimiento, adherencia-deslizamiento, desgaste, cambios superficiales, adherencia del recubrimiento y residuos en condiciones húmedas y lubricadas representativas. Los ensayos de probetas solo sirven para preselección.
3. **Aislar los efectos del material:** comparar A–E en cartuchos de geometría equivalente con montaje y lubricación controlados. Caracterizar las diferencias inevitables de planitud, rugosidad o precarga.
4. **Optimizar por separado la geometría:** comparar orificios y relaciones de transmisión con los pares de materiales cualificados; mantener la geometría original como control.
5. **Ensayar cartuchos completos:** en un banco hidráulico aislado e instrumentado, repetir apertura/cierre y recorridos caliente/frío, pequeños incrementos, inversiones de sentido, caudales bajos, distintas condiciones de alimentación, reposos prolongados y ciclos de desgaste. Repetir tras envejecimiento con dureza del agua y exposición química/de limpieza representativas.
6. **Medir y publicar:** par máximo de arranque y par estabilizado en movimiento de la palanca (N·m), su diferencia, salto aparente y holgura (grados o mm), cambios mínimos distinguibles de forma fiable de Q (L/min) y T (°C), histéresis, deriva, fugas (mL/min), desgaste, residuos, integridad del recubrimiento, presiones/temperaturas e incertidumbre. Registrar ambos sentidos y repeticiones.
7. **Evaluar:** comparar las estimaciones y su incertidumbre con la referencia y los márgenes predefinidos. Solo avanzar si mejora la resolución útil y se conserva un funcionamiento seguro, estable, estanco y suficientemente duradero. Considerar coste de fabricación y facilidad de mantenimiento; no clasificar solo por fricción.

## 5. Seguridad y límites

Este repositorio es una propuesta de investigación, no un producto certificado, un plano de fabricación ni una instrucción de reparación. No instalar componentes experimentales en instalaciones domésticas o de agua potable. Utilizar un banco de laboratorio aislado y protegido; gestionar los riesgos de agua caliente, presión, fugas y quemaduras. Evaluar todo el conjunto en contacto con el agua, incluidos recubrimientos, capas intermedias, lubricantes, juntas y partículas de desgaste liberadas.

Verificar las reglas de conformidad de productos y agua potable del mercado de destino. Son puntos de partida el artículo 11 de la Directiva (UE) 2020/2184 [3](REFERENCES.md#ref-3) y NSF/ANSI/CAN 61 [4](REFERENCES.md#ref-4). La conformidad no puede deducirse de una denominación genérica del material. Evaluar migración de sustancias, efectos sanitarios pertinentes, crecimiento microbiano cuando proceda, integridad del recubrimiento y seguridad mecánica; obtener las evaluaciones o certificaciones requeridas antes del uso previsto.

Para las prestaciones mecánicas, EN 817:2024/AC:2025 (véase el ámbito de aplicación de BS EN 817:2024) [10](REFERENCES.md#ref-10) es un punto de partida para los ensayos de tipo aplicables, entre ellos rendimiento hidráulico, estanqueidad, resistencia a la presión y durabilidad. No cubre los materiales finales en contacto con el agua; no se ha evaluado la conformidad.

## 6. Investigación abierta y reproducibilidad

Publicar métodos, calibración, observaciones brutas, análisis, incertidumbres, fallos de muestras, resultados negativos, cambios de protocolo y replicaciones independientes. Distinguir observaciones, hipótesis y conclusiones validadas. Invitar a especialistas en materiales, tribología, ingeniería sanitaria, fabricantes y accesibilidad a revisar o reproducir los trabajos. Conservar revisiones en Git. Declarar conflictos de intereses y limitaciones; no ocultar conocimientos ni resultados desfavorables.

Esta primera versión no contiene datos experimentales. Las [referencias](REFERENCES.md) comunes documentan investigaciones y marcos de seguridad, no constituyen una prueba de la hipótesis central.

Política de citación: identificar el estudio original, inventor, fabricante u organismo emisor junto a cada afirmación atribuible; distinguir revisión por pares, divulgación de patente, afirmaciones del fabricante y normas. Las publicaciones repetidas del mismo proveedor no son pruebas independientes. Identificar fuentes consultadas y sus límites; no reproducir tablas o figuras de terceros sin autorización. Reconocer las aportaciones previas incluso al proponer nuevas hipótesis o métodos experimentales.

## 7. Licencia

La documentación original se publica bajo [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](LICENSE). Atribución: «Precision ceramic mixer taps project contributors», con el repositorio de origen y la versión cuando estén disponibles. Se permiten redistribución y adaptación, incluido el uso comercial, con sujeción a los términos de la licencia. Las fuentes de terceros conservan sus propios derechos. CC BY 4.0 no concede derechos de patente ni de marca; esta versión no publica diseños de hardware ni software. Consultar el [texto jurídico](https://creativecommons.org/licenses/by/4.0/legalcode.es).
