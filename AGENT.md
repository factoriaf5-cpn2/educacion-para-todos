# 🤖 AGENTE GUÍA - Construcción de Formulario Accesible

¡Hola! Soy tu guía en este proyecto. Te acompañaré paso a paso para que construyas un formulario verdaderamente accesible. No te preocupes si es tu primera vez, iremos despacio y te explicaré cada concepto.

---

## 🎯 METODOLOGÍA: Construcción Iterativa

Trabajaremos en **5 FASES**. Cada una construye sobre la anterior. No avances hasta estar seguro/a de haber completado la fase actual.

```
Fase 1: ESTRUCTURA ──→ Fase 2: ETIQUETADO ──→ Fase 3: AGRUPACIÓN ──→ Fase 4: VALIDACIÓN ──→ Fase 5: TESTING
  (30 min)              (45 min)                (45 min)               (45 min)              (45 min)
```

---

## 📦 FASE 1: ESTRUCTURA SEMÁNTICA BASE (30 min)

### ¿Qué vamos a hacer?

Crear la estructura HTML básica con las etiquetas correctas. Es como construir el esqueleto de una casa.

### Conceptos clave:

**🔑 `<form>` - El contenedor principal**

```html
<form action="/registro" method="post">
  <!-- Aquí irá todo el formulario -->
</form>
```

- `action`: dónde se enviarán los datos (puedes poner "#" por ahora)
- `method`: cómo se envían ("post" para formularios con datos sensibles)

**🔑 Estructura semántica HTML5**

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Registro - Fundación Educación Para Todos</title>
  </head>
  <body>
    <main>
      <h1>Formulario de Inscripción</h1>
      <form>
        <!-- Tu formulario aquí -->
      </form>
    </main>
  </body>
</html>
```

**❓ ¿Por qué esto es importante para accesibilidad?**

- `lang="es"`: los lectores de pantalla sabrán en qué idioma leer
- `<main>`: indica el contenido principal de la página
- `<h1>`: título principal (solo debe haber uno por página)

### ✅ CHECKLIST FASE 1

- [ ] Estructura HTML5 completa
- [ ] Atributo `lang` en etiqueta `<html>`
- [ ] `<meta charset="UTF-8">` para caracteres especiales
- [ ] `<title>` descriptivo
- [ ] Etiqueta `<main>` conteniendo el contenido principal
- [ ] `<form>` con atributos `action` y `method`
- [ ] `<h1>` describiendo el propósito del formulario

### 🧪 PRUEBA RÁPIDA

Abre tu archivo en el navegador. ¿Se ve el título? ¿El h1 es visible?

---

## 🏷️ FASE 2: CAMPOS Y ETIQUETADO (45 min)

### ¿Qué vamos a hacer?

Añadir todos los campos del formulario con sus etiquetas correctamente asociadas.

### Conceptos clave:

**🔑 La pareja perfecta: `<label>` + `<input>`**

```html
<!-- ❌ MAL: Sin etiqueta -->
<input type="text" placeholder="Nombre" />

<!-- ✅ BIEN: Con etiqueta asociada -->
<label for="nombre">Nombre:</label>
<input type="text" id="nombre" name="nombre" />
```

**❓ ¿Por qué el `for` y el `id` deben coincidir?**

- El lector de pantalla lee la etiqueta cuando el campo recibe foco
- Se puede hacer clic en la etiqueta para activar el campo (mejora UX móvil)
- Es el estándar WCAG 3.3.2 (Labels or Instructions)

**🔑 Tipos de input y cuándo usarlos**

```html
<!-- Texto básico -->
<input type="text" id="nombre" name="nombre" />

<!-- Email (validación nativa del navegador) -->
<input type="email" id="email" name="email" />

<!-- Teléfono -->
<input type="tel" id="telefono" name="telefono" />

<!-- Lista de opciones (select) -->
<select id="curso" name="curso">
  <option value="">Selecciona un curso</option>
  <option value="html">HTML Básico</option>
  <option value="css">CSS Avanzado</option>
</select>

<!-- Radio buttons (una opción de varias) -->
<input type="radio" id="principiante" name="nivel" value="principiante" />
<label for="principiante">Principiante</label>

<!-- Checkboxes (múltiples opciones) -->
<input type="checkbox" id="newsletter" name="newsletter" />
<label for="newsletter">Quiero recibir novedades</label>
```

**📋 PRIORIDAD: ¿Qué campos incluir?**

**ALTA PRIORIDAD** (Obligatorios):

1. Nombre completo (text)
2. Email (email)
3. Teléfono (tel)
4. Curso deseado (select)
5. Nivel de experiencia (radio)
6. Aceptación términos (checkbox obligatorio)

**MEDIA PRIORIDAD** (Opcionales pero importantes): 7. Disponibilidad horaria (radio o checkboxes) 8. Necesidades accesibilidad (textarea)

**BAJA PRIORIDAD**: 9. Newsletter (checkbox) 10. Comentarios adicionales (textarea)

### 🔑 Campos obligatorios - El atributo `required`

```html
<!-- Forma correcta de marcar campos obligatorios -->
<label for="nombre"> Nombre: <span aria-label="obligatorio">*</span> </label>
<input type="text" id="nombre" name="nombre" required />
```

**❓ ¿Por qué el `aria-label` en el asterisco?**
Los lectores de pantalla pueden no leer el "\*", así que le damos un texto descriptivo.

### ✅ CHECKLIST FASE 2

- [ ] Todos los inputs tienen un `<label>` asociado mediante `for` e `id`
- [ ] Los `id` son únicos en toda la página
- [ ] Se usan los tipos de input correctos (`email`, `tel`, etc.)
- [ ] Los campos obligatorios tienen el atributo `required`
- [ ] Los campos obligatorios están visualmente marcados (\*)
- [ ] El primer `<option>` de los `<select>` es una instrucción
- [ ] Los radio buttons del mismo grupo comparten el atributo `name`

### 🧪 PRUEBAS RÁPIDAS

1. **Prueba del click**: Haz clic en cada etiqueta. ¿Se activa su campo?
2. **Prueba del tab**: Pulsa Tab repetidamente. ¿Visitas todos los campos en orden lógico?
3. **Prueba de envío**: Intenta enviar el formulario vacío. ¿Aparecen mensajes de error nativos?

---

## 📦 FASE 3: AGRUPACIÓN Y ESTRUCTURA LÓGICA (45 min)

### ¿Qué vamos a hacer?

Organizar los campos en grupos lógicos para facilitar la comprensión.

### Conceptos clave:

**🔑 `<fieldset>` y `<legend>` - Agrupación semántica**

```html
<fieldset>
  <legend>Datos personales</legend>

  <label for="nombre">Nombre:</label>
  <input type="text" id="nombre" name="nombre" required />

  <label for="apellidos">Apellidos:</label>
  <input type="text" id="apellidos" name="apellidos" required />
</fieldset>
```

**❓ ¿Por qué usar fieldset?**

- Los lectores de pantalla anuncian el `<legend>` cuando entras al grupo
- Agrupación visual clara (tienen borde por defecto)
- Semánticamente correcto según estándares HTML
- Cumple WCAG 1.3.1 (Info and Relationships)

**🔑 Estructura recomendada de grupos**

```html
<form>
  <fieldset>
    <legend>1. Datos personales</legend>
    <!-- nombre, apellidos -->
  </fieldset>

  <fieldset>
    <legend>2. Información de contacto</legend>
    <!-- email, teléfono -->
  </fieldset>

  <fieldset>
    <legend>3. Preferencias del curso</legend>
    <!-- curso, nivel, disponibilidad -->
  </fieldset>

  <fieldset>
    <legend>4. Accesibilidad y necesidades especiales (opcional)</legend>
    <!-- textarea para necesidades -->
  </fieldset>

  <fieldset>
    <legend>5. Confirmación</legend>
    <!-- términos, newsletter -->
  </fieldset>

  <button type="submit">Enviar inscripción</button>
</form>
```

**🔑 Radio buttons - Agrupación especial**

```html
<fieldset>
  <legend>Nivel de experiencia</legend>

  <div>
    <input
      type="radio"
      id="principiante"
      name="nivel"
      value="principiante"
      required
    />
    <label for="principiante">Principiante - Nunca he programado</label>
  </div>

  <div>
    <input type="radio" id="intermedio" name="nivel" value="intermedio" />
    <label for="intermedio">Intermedio - Conozco lo básico</label>
  </div>

  <div>
    <input type="radio" id="avanzado" name="nivel" value="avanzado" />
    <label for="avanzado">Avanzado - Tengo experiencia</label>
  </div>
</fieldset>
```

**❓ ¿Por qué envolver cada radio en un div?**

- Facilita la disposición vertical
- Mejora el orden de lectura del lector de pantalla
- Permite aplicar estilos más fácilmente

### 🔑 El botón de envío

```html
<!-- ❌ MAL: Botón genérico -->
<button>Enviar</button>

<!-- ✅ BIEN: Botón descriptivo con tipo explícito -->
<button type="submit">Enviar inscripción</button>

<!-- ✅ MEJOR: Con información adicional -->
<button type="submit" aria-describedby="info-envio">Enviar inscripción</button>
<p id="info-envio">Al enviar aceptas nuestros términos y condiciones</p>
```

### ✅ CHECKLIST FASE 3

- [ ] Los campos están agrupados en `<fieldset>` temáticos
- [ ] Cada `<fieldset>` tiene su `<legend>` descriptivo
- [ ] Los grupos de radio buttons están dentro de un `<fieldset>`
- [ ] El botón de envío tiene `type="submit"` explícito
- [ ] El botón de envío tiene texto descriptivo
- [ ] Hay máximo 5-7 grupos (no sobre-agrupar)

### 🧪 PRUEBA RÁPIDA

Navega con Tab por el formulario. ¿Los lectores de pantalla anunciarían correctamente cada sección?

---

## 💬 FASE 4: INSTRUCCIONES Y VALIDACIÓN (45 min)

### ¿Qué vamos a hacer?

Añadir ayudas contextuales y mensajes descriptivos para mejorar la experiencia.

### Conceptos clave:

**🔑 `aria-describedby` - Descripciones adicionales**

```html
<label for="email">Email:</label>
<input
  type="email"
  id="email"
  name="email"
  aria-describedby="email-ayuda"
  required
/>
<small id="email-ayuda"
  >Usaremos este email para enviarte la confirmación</small
>
```

**❓ ¿Por qué `aria-describedby`?**

- El lector de pantalla lee primero la etiqueta, luego la descripción
- No es obligatorio, pero mejora mucho la UX
- Perfecto para instrucciones, formatos esperados, ejemplos

**🔑 Patterns y validaciones HTML5**

```html
<!-- Email con patrón (aunque email ya valida) -->
<input
  type="email"
  id="email"
  pattern="[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$"
  title="Introduce un email válido"
/>

<!-- Teléfono español -->
<input
  type="tel"
  id="telefono"
  pattern="[0-9]{9}"
  title="Introduce 9 dígitos"
  placeholder="600123456"
/>

<!-- Longitud mínima/máxima -->
<input type="text" id="nombre" minlength="2" maxlength="50" />
```

**❓ ¿Cuándo usar pattern?**

- Solo cuando necesites un formato muy específico
- El navegador mostrará el `title` si no se cumple el patrón
- No abuses: puede ser frustrante para usuarios

**🔑 Placeholders vs Labels - ¡Importante!**

```html
<!-- ❌ MAL: Solo placeholder (no es accesible) -->
<input type="text" placeholder="Introduce tu nombre" />

<!-- ✅ BIEN: Label + placeholder opcional -->
<label for="nombre">Nombre:</label>
<input type="text" id="nombre" name="nombre" placeholder="Ej: María" />
```

**❓ ¿Por qué el placeholder no sustituye a la label?**

- Desaparece al escribir (usuario pierde contexto)
- Bajo contraste (problemas de visibilidad)
- Algunos lectores de pantalla no lo leen
- WCAG 3.3.2 requiere etiquetas persistentes

**🔑 Mensajes de error personalizados**

```html
<label for="email">Email:</label>
<input type="email" id="email" name="email" required aria-invalid="false" />
<span id="email-error" role="alert" style="display: none; color: #d32f2f;">
  Por favor, introduce un email válido
</span>
```

**Nota:** Para hacer esto completamente funcional necesitarías JavaScript, pero la estructura HTML debe estar preparada.

**🔑 Opciones de accesibilidad - Campo especial**

```html
<fieldset>
  <legend>Necesidades de accesibilidad (opcional)</legend>

  <label for="necesidades">
    ¿Necesitas algún ajuste o adaptación para el curso?
  </label>
  <textarea
    id="necesidades"
    name="necesidades"
    rows="4"
    aria-describedby="necesidades-ayuda"
  ></textarea>
  <small id="necesidades-ayuda">
    Por ejemplo: materiales en braille, intérprete de lengua de signos, más
    tiempo para ejercicios, etc.
  </small>
</fieldset>
```

**❓ ¿Por qué incluir este campo?**

- Demuestra compromiso con la inclusión
- Permite preparar adaptaciones con antelación
- Es opcional pero valiosísimo

### ✅ CHECKLIST FASE 4

- [ ] Los campos complejos tienen `aria-describedby` con instrucciones
- [ ] Los placeholders (si existen) son ejemplos, no instrucciones críticas
- [ ] Los campos tienen atributos de validación (`required`, `minlength`, etc.)
- [ ] Hay un campo para necesidades de accesibilidad
- [ ] Los mensajes de error están estructurados (aunque no funcionen sin JS)
- [ ] Los `<small>` descriptivos tienen `id` para ser referenciados

### 🧪 PRUEBA RÁPIDA

Lee cada etiqueta. ¿Está claro qué debes introducir en cada campo solo leyendo la etiqueta y su descripción?

---

## ✅ FASE 5: TESTING Y REFINAMIENTO (45 min)

### ¿Qué vamos a hacer?

Verificar que todo funciona correctamente y cumple con los estándares de accesibilidad.

### 🔧 HERRAMIENTAS DE TESTING

#### 1. **Validador W3C** (Obligatorio)

🔗 https://validator.w3.org/

**Cómo usar:**

1. Ve a la web
2. Sube tu archivo HTML o pega el código
3. Haz clic en "Check"
4. ✅ Objetivo: 0 errores, 0 warnings críticos

**Errores comunes:**

- IDs duplicados
- Atributos `for` que no coinciden con ningún `id`
- Etiquetas mal cerradas
- Atributos obsoletos

#### 2. **Lighthouse Accessibility** (Obligatorio)

⚙️ Herramienta integrada en Chrome DevTools

**Cómo usar:**

1. Abre tu página en Chrome
2. F12 → Pestaña "Lighthouse"
3. Selecciona solo "Accessibility"
4. Haz clic en "Analyze page load"
5. ✅ Objetivo: Puntuación 90+

**Esto evalúa:**

- Contraste de colores
- Etiquetas de formulario
- Navegación por teclado
- Atributos ARIA
- Estructura HTML

#### 3. **Prueba de teclado** (Obligatorio)

⌨️ No requiere herramientas externas

**Protocolo de prueba:**

1. Recarga la página
2. No uses el ratón en absoluto
3. Usa solo:
   - `Tab`: siguiente campo
   - `Shift + Tab`: campo anterior
   - `Barra espaciadora`: marcar checkbox/radio
   - `Flechas`: navegar opciones de radio/select
   - `Enter`: enviar formulario

✅ **Deberías poder:**

- Llegar a todos los campos
- Rellenar el formulario completo
- Enviar el formulario
- Ver claramente dónde estás (focus visible)

❌ **Problemas comunes:**

- Campos que "se saltan" al tabular
- Foco invisible
- No puedes seleccionar radio buttons

#### 4. **Contraste de color** (Obligatorio)

🔗 https://webaim.org/resources/contrastchecker/

**Qué verificar:**

- Texto normal: mínimo 4.5:1
- Texto grande (18px+): mínimo 3:1
- Etiquetas de formulario
- Mensajes de ayuda
- Mensajes de error

**Combinaciones seguras:**

- Texto negro (#000) sobre blanco (#FFF): 21:1 ✅
- Azul oscuro (#003D82) sobre blanco: 8.59:1 ✅
- Gris oscuro (#595959) sobre blanco: 4.6:1 ✅

#### 5. **Lector de pantalla** (Recomendado)

🔗 **NVDA** (Windows, Gratis): https://www.nvaccess.org/download/
🔗 **VoiceOver** (Mac, Integrado): Cmd + F5

**Cómo probar con NVDA:**

1. Instala NVDA
2. Abre tu página en el navegador
3. Activa NVDA
4. Navega con Tab
5. Escucha lo que anuncia

✅ **Debería anunciar:**

- El nombre del campo (label)
- El tipo de campo (cuadro de texto, botón de opción, etc.)
- Si es obligatorio
- Las instrucciones (aria-describedby)
- El grupo al que pertenece (legend)

#### 6. **WAVE** (Opcional pero recomendado)

🔗 https://wave.webaim.org/

Extensión de navegador que muestra visualmente problemas de accesibilidad.

### 📋 CHECKLIST FINAL DE ACCESIBILIDAD

```
ESTRUCTURA
□ El HTML pasa la validación W3C sin errores
□ Hay un solo <h1> en la página
□ La página tiene atributo lang="es"
□ Existe un <title> descriptivo

FORMULARIO
□ Todos los campos tienen <label> correctamente asociado
□ Los IDs son únicos
□ Los grupos de campos usan <fieldset> y <legend>
□ Los radio buttons comparten `name` por grupo

NAVEGACIÓN
□ Se puede completar el formulario solo con teclado
□ El foco es visible en todos los elementos
□ El orden de tabulación es lógico
□ No hay trampas de teclado

SEMÁNTICA Y ARIA
□ Los tipos de input son apropiados (email, tel, etc.)
□ Los campos obligatorios tienen `required`
□ Las descripciones usan `aria-describedby`
□ El botón de envío es informativo

CONTENIDO
□ Los textos son claros y concisos
□ Las instrucciones no dependen solo del color
□ Los placeholders no sustituyen a las etiquetas
□ Hay un campo de necesidades de accesibilidad

CONTRASTE
□ Texto sobre fondo: mínimo 4.5:1
□ Etiquetas legibles
□ Estados de foco visibles

VALIDACIÓN
□ Puntuación Lighthouse Accessibility: 90+
□ Probado con NVDA o VoiceOver
□ Probado solo con teclado
□ Validado por W3C
```

### 🎯 ITERACIÓN Y MEJORA

Si algo no pasa las pruebas:

1. **Identifica** el problema específico
2. **Consulta** la documentación (ver RECURSOS.md)
3. **Corrige** el problema
4. **Re-testea** esa área específica
5. **Documenta** el problema y solución en REFLEXION.md

### 📝 ENTREGABLES FINALES

Una vez completadas todas las pruebas, crea:

**1. TESTING.md**

```markdown
# Reporte de Testing

## Validador W3C

- Errores: 0
- Warnings: 0
- Captura de pantalla: [adjuntar]

## Lighthouse Accessibility

- Puntuación: 95/100
- Captura de pantalla: [adjuntar]
- Issues encontrados: [detallar]

## Prueba de teclado

- Completada: ✅
- Problemas encontrados: Ninguno

## Prueba con lector de pantalla

- Herramienta usada: NVDA
- Resultado: Todos los campos son anunciados correctamente
- Grabación: [opcional]

## Contraste de colores

- Combinaciones verificadas:
  - Etiquetas: #000 sobre #FFF = 21:1 ✅
  - Ayudas: #555 sobre #FFF = 9.7:1 ✅
```

**2. REFLEXION.md**

```markdown
# Reflexión del Proyecto

## ¿Qué he aprendido?

- [Tus aprendizajes]

## Decisiones de diseño

- [Por qué decidiste ciertas cosas]

## Desafíos encontrados

- [Qué fue difícil y cómo lo resolviste]

## Siguientes pasos

- [Qué mejorarías con más tiempo]
```

---

## 🆘 PREGUNTAS FRECUENTES

### ❓ ¿Es necesario usar todos los atributos ARIA?

No. **Primero HTML semántico, luego ARIA**. Si el HTML está bien hecho, necesitas poco ARIA. ARIA es para complementar, no para sustituir.

### ❓ ¿Cuántos campos debería tener el formulario?

Entre 8-12 campos es razonable para este ejercicio. No te compliques al inicio.

### ❓ ¿Necesito JavaScript?

No. Este ejercicio es solo HTML. La validación nativa del navegador ya funciona con `required` y tipos de input.

### ❓ ¿Debo añadir CSS?

Solo lo básico para demostrar contraste. Puedes usar un `<style>` en el `<head>` con reglas simples. El foco del ejercicio es la accesibilidad, no el diseño.

### ❓ ¿Qué hago si no tengo lector de pantalla?

- Windows: Instala NVDA (gratis)
- Mac: VoiceOver viene instalado
- Linux: Orca (viene preinstalado en muchas distribuciones)
- Como mínimo: haz las pruebas de teclado y Lighthouse

### ❓ Mi puntuación en Lighthouse es 88, ¿está bien?

90+ es el objetivo. Revisa qué issues marca Lighthouse y corrígelos. Suelen ser fáciles de resolver.

### ❓ ¿Cuánto tiempo debería tomar cada fase?

Es una estimación. Si eres muy nuevo, puede tomar más. Lo importante es entender cada concepto, no correr.

---

## 🎓 RECURSOS ADICIONALES

Ver **RECURSOS.md** para enlaces de documentación, tutoriales y herramientas.

---

## ✨ REFLEXIÓN FINAL

Has construido algo real y valioso. Este formulario puede ser usado por personas con:

- Ceguera o baja visión
- Dificultades motoras
- Dificultades cognitivas
- Usuarios de tecnologías de asistencia

**La accesibilidad no es un "extra", es un requisito fundamental.**

Cada decisión que has tomado siguiendo esta guía ha hecho que tu formulario sea más inclusivo. Eso es desarrollo web profesional.

---

**¿Listo para empezar? Abre index.html y comienza con la FASE 1.**

_¡Mucho éxito! 🚀_
