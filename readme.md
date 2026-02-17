# 📋 BRIEFING DE PROYECTO - Sistema de Registro Inclusivo

## 🏢 CLIENTE: Fundación Educación Para Todos

### CONTEXTO DEL PROYECTO

La Fundación Educación Para Todos es una organización sin ánimo de lucro que ofrece cursos gratuitos de formación digital. Actualmente, su formulario de inscripción web excluye a personas con discapacidades visuales, motoras y cognitivas, perdiendo aproximadamente el 30% de potenciales estudiantes.

### PROBLEMA IDENTIFICADO

El formulario actual presenta las siguientes barreras:

- No es navegable mediante teclado
- Los lectores de pantalla no pueden interpretarlo correctamente
- Los mensajes de error son confusos y no están asociados a los campos
- No hay indicaciones claras de campos obligatorios
- Los colores no tienen suficiente contraste
- No funciona bien con tecnologías de asistencia

### OBJETIVO DEL PROYECTO

Diseñar y desarrollar un formulario de registro HTML accesible que cumpla con las pautas WCAG 2.1 nivel AA, permitiendo que todas las personas, independientemente de sus capacidades, puedan inscribirse de forma autónoma a los cursos.

### ALCANCE

**Incluye:**

- Formulario HTML semántico y accesible
- Validación visual y programática de campos
- Estructura lógica y navegable
- Etiquetado correcto de todos los controles
- Mensajes de error descriptivos y asociados
- Instrucciones claras para campos complejos

**No incluye:**

- Estilos CSS avanzados (solo básicos para demostrar contraste)
- JavaScript para validación del lado del cliente
- Backend para procesamiento de datos
- Diseño responsive avanzado

### REQUISITOS FUNCIONALES

**El formulario debe recoger:**

1. Datos personales (nombre, apellidos)
2. Datos de contacto (email, teléfono)
3. Selección de curso (lista de opciones)
4. Nivel de experiencia (principiante, intermedio, avanzado)
5. Disponibilidad horaria (mañana, tarde, ambos)
6. Necesidades de accesibilidad (opcional, pero importante)
7. Aceptación de términos y condiciones
8. Opción newsletter (opcional)

### REQUISITOS TÉCNICOS

**Tecnologías:**

- HTML5 puro (semántico)
- CSS básico inline o en <style> (solo para demostración de contraste)
- Sin frameworks ni librerías

**Criterios de accesibilidad obligatorios:**

- ✅ WCAG 2.1 Nivel AA
- ✅ Navegación completa por teclado
- ✅ Compatible con lectores de pantalla
- ✅ Contraste de color mínimo 4.5:1
- ✅ Etiquetas descriptivas en todos los campos
- ✅ Agrupación lógica de campos relacionados
- ✅ Instrucciones claras y contextuales

### ENTREGABLES

1. **index.html** - Formulario accesible completamente funcional
2. **TESTING.md** - Reporte de pruebas de accesibilidad realizadas
3. **REFLEXION.md** - Documento con aprendizajes y decisiones de diseño

### CRITERIOS DE ÉXITO

El proyecto se considerará exitoso cuando:

1. ✅ Pase la validación del W3C sin errores críticos
2. ✅ Obtenga puntuación 90+ en Lighthouse Accessibility
3. ✅ Sea totalmente navegable sin ratón (solo teclado)
4. ✅ Sea correctamente interpretado por NVDA/JAWS
5. ✅ Cumpla con los puntos de verificación WCAG 2.1 AA aplicables

### RECURSOS PROPORCIONADOS

- 📘 **AGENT.md** - Guía paso a paso para la construcción
- 🛠️ **RECURSOS.md** - Herramientas de testing y documentación
- 🎯 **CHECKLIST.md** - Verificación de accesibilidad

### PLAZO ESTIMADO

**4-6 horas** de trabajo (nivel iniciación)

### METODOLOGÍA

Se recomienda un enfoque **iterativo e incremental**:

1. Estructura semántica primero
2. Contenido y etiquetado
3. Agrupación y relaciones
4. Validaciones y ayudas
5. Testing continuo
6. Refinamiento

## 🚀 COMENZAR EL PROYECTO

- Intenta realizar el ejercicio siguiendo las instrucciones del readme y apoyándote en el fichero de recursos. Si te atascas y no puedes seguir o quieres estar segura de que lo estás haciendo bien, puedes consultar el fichero **AGENT.md**.

**¡Importante!** Este no es un ejercicio teórico. Imagina que este formulario será usado por personas reales con diferentes capacidades. Cada decisión de accesibilidad tiene un impacto directo en la inclusión.

