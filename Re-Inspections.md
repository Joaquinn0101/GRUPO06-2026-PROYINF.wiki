## Corrección Implementada

Luego de analizar las recomendaciones entregadas por SonarCloud, se corrigieron ambos *quality issues* detectados en el archivo `Proyecto/backend/calculadora.js`.

La modificación consistió en reemplazar el uso de la función global:

```js
parseFloat(...)
```

por el método estático recomendado:

```js
Number.parseFloat(...)
```

Esta corrección fue aplicada en las líneas 21 y 29 del archivo `calculadora.js`.

### Código corregido

```js
return Number.parseFloat((amount / termMonths).toFixed(2));
```

```js
return Number.parseFloat(installment.toFixed(2));
```

## Justificación de la Corrección

Se decidió abordar ambas recomendaciones, ya que corresponden a *Code Smells* de severidad menor, con bajo esfuerzo de corrección y sin impacto negativo en la lógica funcional del sistema.

El cambio mejora la consistencia y mantenibilidad del código JavaScript, utilizando una forma más explícita de conversión numérica mediante la clase `Number`.

## Re-inspección del Código

Posterior a la corrección, se realizó un nuevo `push` al repositorio para que SonarCloud ejecutara nuevamente el análisis del proyecto.

La re-inspección permitió verificar que los *quality issues* asociados al uso de `parseFloat` fueron corregidos en el archivo `Proyecto/backend/calculadora.js`.

La evidencia de esta re-inspección fue versionada en la carpeta `inspections/`, junto con el screenshot de la inspección inicial.

Evidencia también disponible:

<img width="1917" height="997" alt="Re-Inspections_1" src="https://github.com/user-attachments/assets/10899f09-d1da-413b-b1ad-0d8dd1099d21" />
<img width="1612" height="800" alt="Re_Inspections_2" src="https://github.com/user-attachments/assets/db2c43a6-a29d-489e-8630-448aadb446ed" />
