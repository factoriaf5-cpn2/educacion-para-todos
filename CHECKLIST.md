# ✅ CHECKLIST DE ACCESIBILIDAD

Usa esta lista para verificar que tu formulario cumple todos los criterios de accesibilidad.

---

## 🏗️ ESTRUCTURA HTML

### Documento

- [ ] `<!DOCTYPE html>` al inicio del documento
- [ ] Etiqueta `<html lang="es">`
- [ ] `<meta charset="UTF-8">` en el `<head>`
- [ ] `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- [ ] `<title>` descriptivo y único
- [ ] Solo UN `<h1>` en toda la página

### Semántica

- [ ] Uso de `<main>` para el contenido principal
- [ ] El formulario está dentro de etiqueta `<form>`
- [ ] `<form>` tiene atributos `action` y `method`
- [ ] Validación W3C sin errores críticos

---

## 📝 CAMPOS DE FORMULARIO

### Etiquetado

- [ ] Todos los campos tienen `<label>` asociado
- [ ] Cada `<label>` tiene atributo `for`
- [ ] Cada campo tiene atributo `id` único
- [ ] Los valores de `for` e `id` coinciden
- [ ] Las etiquetas tienen texto descriptivo
- [ ] No se usan placeholders como única etiqueta

### Tipos de Input

- [ ] Email usa `type="email"`
- [ ] Teléfono usa `type="tel"`
- [ ] Campos de texto usan `type="text"`
- [ ] Checkboxes usan `type="checkbox"`
- [ ] Radio buttons usan `type="radio"`

### Campos Obligatorios

- [ ] Los campos obligatorios tienen atributo `required`
- [ ] Los campos obligatorios están marcados visualmente (\*)
- [ ] Hay una leyenda explicando qué significa \* (al inicio o final)
- [ ] El asterisco tiene `aria-label="obligatorio"` o similar

### Nombres (name attribute)

- [ ] Todos los campos tienen atributo `name`
- [ ] Los radio buttons del mismo grupo comparten el mismo `name`
- [ ] Los nombres son descriptivos y únicos (salvo radio groups)

---

## 🗂️ AGRUPACIÓN Y ORGANIZACIÓN

### Fieldsets

- [ ] Los campos relacionados están en `<fieldset>`
- [ ] Cada `<fieldset>` tiene su `<legend>`
- [ ] Los `<legend>` son descriptivos
- [ ] Los grupos de radio buttons están en `<fieldset>`
- [ ] Los grupos de checkboxes relacionados están en `<fieldset>`

### Estructura Lógica

- [ ] Los campos están en orden lógico
- [ ] Los grupos siguen un flujo natural
- [ ] No hay más de 5-7 fieldsets (no sobre-agrupar)

---

## 💬 DESCRIPCIONES E INSTRUCCIONES

### Ayudas Contextuales

- [ ] Los campos complejos tienen instrucciones
- [ ] Las instrucciones usan `aria-describedby`
- [ ] Las instrucciones tienen `id` único
- [ ] El `id` de la instrucción coincide con el `aria-describedby` del campo

### Placeholders (opcional)

- [ ] Los placeholders son ejemplos, no instrucciones
- [ ] Hay etiqueta además del placeholder
- [ ] El placeholder no contiene información crítica

### Mensajes de Error (estructura)

- [ ] Hay contenedores para mensajes de error
- [ ] Los contenedores tienen `id` único
- [ ] Los contenedores están ocultos inicialmente
- [ ] Tienen atributo `role="alert"` o `aria-live="polite"`

---

## 🎨 CONTRASTE Y VISUAL

### Contraste de Color

- [ ] Texto sobre fondo: mínimo 4.5:1
- [ ] Etiquetas legibles: 4.5:1
- [ ] Mensajes de ayuda: 4.5:1
- [ ] Mensajes de error: 4.5:1
- [ ] Texto grande (18px+): mínimo 3:1
- [ ] Verificado con WebAIM Contrast Checker

### Estados de Foco

- [ ] El foco del teclado es visible
- [ ] El foco tiene suficiente contraste
- [ ] El foco no depende solo del color
- [ ] Todos los elementos interactivos pueden recibir foco

### No Dependencia del Color

- [ ] Los campos obligatorios no se indican solo con color
- [ ] Los errores no se indican solo con color
- [ ] Hay indicadores textuales además del color

---

## ⌨️ NAVEGACIÓN POR TECLADO

### Accesibilidad con Teclado

- [ ] Todos los campos son alcanzables con `Tab`
- [ ] `Shift + Tab` navega hacia atrás
- [ ] El orden de tabulación es lógico
- [ ] Los radio buttons se navegan con flechas ↑↓
- [ ] Los checkboxes se marcan con `Espacio`
- [ ] Los radio buttons se seleccionan con `Espacio`
- [ ] El formulario se envía con `Enter` desde el botón submit
- [ ] No hay trampas de teclado (zonas de las que no puedes salir)

### Focus Visible

- [ ] El elemento enfocado es siempre visible
- [ ] No se ha eliminado el outline sin alternativa
- [ ] El foco no se pierde al navegar

---

## 🔘 ELEMENTOS ESPECÍFICOS

### Select (desplegables)

- [ ] Tiene `<label>` asociado
- [ ] La primera opción es una instrucción (ej: "Selecciona un curso")
- [ ] La primera opción tiene `value=""` vacío
- [ ] Tiene atributo `name` e `id`

### Radio Buttons

- [ ] Están dentro de un `<fieldset>`
- [ ] El `<legend>` describe el grupo
- [ ] Todos los del grupo comparten el mismo `name`
- [ ] Cada radio tiene `id` único
- [ ] Cada radio tiene su `<label>` con `for`
- [ ] Al menos uno tiene `required` (si es obligatorio el grupo)
- [ ] Cada opción tiene un `value` descriptivo

### Checkboxes

- [ ] Tienen `<label>` asociado con `for`
- [ ] Tienen `id` único
- [ ] Tienen `name` (puede repetirse si es un grupo)
- [ ] Si son grupo, están en `<fieldset>` con `<legend>`

### Textarea

- [ ] Tiene `<label>` asociado
- [ ] Tiene `rows` y `cols` (o definido en CSS)
- [ ] Si tiene límite de caracteres, se indica
- [ ] Tiene `name` e `id`

### Botón de Envío

- [ ] Es un `<button>` no un `<input type="submit">`
- [ ] Tiene `type="submit"` explícito
- [ ] Tiene texto descriptivo (no solo "Enviar")
- [ ] El texto describe la acción (ej: "Enviar inscripción")

---

## 🧪 TESTING AUTOMATIZADO

### Lighthouse (Chrome DevTools)

- [ ] Ejecutado en la página
- [ ] Puntuación Accessibility: 90+
- [ ] Todos los issues reportados están resueltos o justificados
- [ ] Captura de pantalla guardada

### W3C Validator

- [ ] HTML validado
- [ ] 0 errores
- [ ] 0 warnings críticos
- [ ] Captura de pantalla guardada

### WAVE o axe DevTools

- [ ] Escaneado con al menos una herramienta
- [ ] No hay errores (iconos rojos en WAVE)
- [ ] Warnings revisados y justificados
- [ ] Captura de pantalla guardada

---

## 🎧 TESTING CON LECTOR DE PANTALLA

### NVDA (Windows) o VoiceOver (Mac)

- [ ] El lector anuncia las etiquetas de los campos
- [ ] El lector indica el tipo de campo
- [ ] El lector indica si el campo es obligatorio
- [ ] Las instrucciones (`aria-describedby`) se leen
- [ ] Los `<legend>` de los `<fieldset>` se anuncian
- [ ] Los errores serían anunciados (si existieran)
- [ ] El formulario se puede completar con el lector activo

### Prueba Completa

- [ ] Has completado el formulario entero usando solo el lector de pantalla
- [ ] No hay confusión sobre qué introducir en cada campo
- [ ] El orden de lectura es lógico

---

## 📱 RESPONSIVE Y VIEWPORT

### Mobile-Friendly

- [ ] `<meta name="viewport">` presente
- [ ] El formulario es usable en móvil (sin zoom)
- [ ] Los campos son lo suficientemente grandes (44x44px mínimo)
- [ ] Probado en tamaño de pantalla pequeña

---

## 📄 CONTENIDO Y LENGUAJE

### Claridad

- [ ] Las etiquetas son claras y concisas
- [ ] No hay jerga innecesaria
- [ ] Las instrucciones son simples
- [ ] Lenguaje en segunda persona (tú/usted)

### Instrucciones

- [ ] Hay una introducción al formulario
- [ ] Se explica qué campos son obligatorios (leyenda)
- [ ] Se explica para qué se usarán los datos (si aplica)
- [ ] Hay información de contacto si hay dudas

---

## 🎯 WCAG 2.1 NIVEL AA - CRITERIOS ESPECÍFICOS

### Perceptible

- [ ] **1.3.1** Info and Relationships: Estructura semántica correcta
- [ ] **1.4.3** Contraste (Minimum): 4.5:1 para texto normal

### Operable

- [ ] **2.1.1** Keyboard: Todo operable con teclado
- [ ] **2.4.3** Focus Order: Orden lógico de foco
- [ ] **2.4.7** Focus Visible: Foco siempre visible

### Comprensible

- [ ] **3.2.2** On Input: Cambiar un campo no causa cambios inesperados
- [ ] **3.3.1** Error Identification: Errores identificados (estructura)
- [ ] **3.3.2** Labels or Instructions: Etiquetas e instrucciones presentes
- [ ] **3.3.3** Error Suggestion: Sugerencias de corrección (estructura)

### Robusto

- [ ] **4.1.2** Name, Role, Value: Elementos identificables programáticamente
- [ ] **4.1.3** Status Messages: Mensajes de estado (roles ARIA)

---

## 📋 ENTREGABLES

### Archivos

- [ ] `index.html` completo y funcional
- [ ] `TESTING.md` con resultados de todas las pruebas
- [ ] `REFLEXION.md` con aprendizajes

### TESTING.md debe incluir:

- [ ] Resultados W3C Validator (captura)
- [ ] Resultados Lighthouse (captura + puntuación)
- [ ] Resultados contraste de colores (combinaciones probadas)
- [ ] Resultados prueba de teclado (descripción)
- [ ] Resultados lector de pantalla (descripción)
- [ ] Lista de problemas encontrados y cómo se resolvieron

### REFLEXION.md debe incluir:

- [ ] Qué aprendiste
- [ ] Decisiones de diseño justificadas
- [ ] Desafíos y cómo los resolviste
- [ ] Qué mejorarías con más tiempo

---

## ✨ EXTRA - BUENAS PRÁCTICAS

### Bonus (No obligatorio)

- [ ] Campo de necesidades de accesibilidad incluido
- [ ] Indicador de progreso si el formulario tiene varias páginas
- [ ] Confirmación visual de envío exitoso
- [ ] Autocompletado (`autocomplete`) en campos apropiados
- [ ] Agrupación visual consistente con agrupación semántica
- [ ] CSS básico para mejorar legibilidad

---

## 🎓 CRITERIOS DE EVALUACIÓN

### Aprobado (Mínimo)

- [ ] ✅ W3C Validator sin errores
- [ ] ✅ Lighthouse Accessibility: 80+
- [ ] ✅ Navegable completamente con teclado
- [ ] ✅ Todos los campos tienen etiquetas
- [ ] ✅ Contraste adecuado

### Notable

Todo lo anterior +

- [ ] ⭐ Lighthouse: 90+
- [ ] ⭐ Uso correcto de fieldsets y legends
- [ ] ⭐ Descripciones con aria-describedby
- [ ] ⭐ Probado con lector de pantalla

### Sobresaliente

Todo lo anterior +

- [ ] 🌟 Lighthouse: 95-100
- [ ] 🌟 TESTING.md completo y detallado
- [ ] 🌟 REFLEXION.md con análisis profundo
- [ ] 🌟 Campo de necesidades de accesibilidad
- [ ] 🌟 Documentación de decisiones de diseño

---

## 🔄 PROCESO DE VERIFICACIÓN RECOMENDADO

### Durante el desarrollo:

1. Comprobar cada 30 min: Prueba de teclado rápida
2. Al terminar cada fase: W3C Validator
3. Antes de testing final: Lighthouse

### Testing final:

1. W3C Validator → corregir errores
2. Lighthouse → corregir issues
3. Contraste de colores → verificar todos
4. Prueba completa con teclado → documentar
5. Prueba con lector de pantalla → documentar
6. Crear TESTING.md y REFLEXION.md

---

## ✅ FIRMA DE COMPLETITUD

Una vez completado todo:

```
Yo, [TU NOMBRE], confirmo que:
- He verificado todos los puntos de este checklist
- He realizado todas las pruebas requeridas
- He documentado mis resultados en TESTING.md
- He reflexionado sobre mi aprendizaje en REFLEXION.md
- Mi formulario es accesible para personas con diversas capacidades

Fecha: [FECHA]
```

---

**¡Usa este checklist en cada revisión! Imprímelo si quieres ir marcando físicamente cada punto.**

_La accesibilidad es un proceso, no un destino. ✨_
