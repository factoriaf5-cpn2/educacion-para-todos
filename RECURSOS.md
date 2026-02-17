# 🛠️ RECURSOS Y HERRAMIENTAS

Guía completa de recursos para construir y testear tu formulario accesible.

---

## 📚 DOCUMENTACIÓN OFICIAL

### Estándares y Guías

**🔗 WCAG 2.1 (Web Content Accessibility Guidelines)**

- Web: https://www.w3.org/WAI/WCAG21/quickref/
- Versión español: https://www.w3.org/WAI/standards-guidelines/wcag/es
- **Qué es:** El estándar internacional de accesibilidad web
- **Cuándo consultar:** Cuando tengas dudas sobre si algo es accesible

**🔗 MDN Web Docs - Accesibilidad**

- Web: https://developer.mozilla.org/es/docs/Web/Accessibility
- **Qué es:** Documentación técnica de Mozilla con ejemplos
- **Cuándo consultar:** Para entender cómo implementar elementos HTML accesibles

**🔗 WAI-ARIA Authoring Practices**

- Web: https://www.w3.org/WAI/ARIA/apg/
- **Qué es:** Patrones de diseño accesibles con código
- **Cuándo consultar:** Para implementar componentes complejos

### HTML y Formularios

**🔗 MDN - Formularios HTML**

- Web: https://developer.mozilla.org/es/docs/Learn/Forms
- **Qué es:** Tutorial completo de formularios
- **Cuándo consultar:** Para entender cada elemento de formulario

**🔗 HTML Living Standard**

- Web: https://html.spec.whatwg.org/multipage/forms.html
- **Qué es:** Especificación oficial de HTML
- **Cuándo consultar:** Para detalles técnicos específicos

---

## 🧪 HERRAMIENTAS DE TESTING

### 1. Validación de Código

#### **W3C Markup Validator** ⭐ OBLIGATORIO

- 🔗 https://validator.w3.org/
- **Función:** Valida que tu HTML sea correcto según estándares
- **Cómo usar:**
  1. Ve a la web
  2. Opción 1: Sube tu archivo HTML
  3. Opción 2: Pega tu código directamente
  4. Haz clic en "Check"
- **Objetivo:** 0 errores, 0 warnings
- **Precio:** Gratis

#### **Nu Html Checker** (Alternativa)

- 🔗 https://validator.w3.org/nu/
- Es el validador moderno del W3C

### 2. Auditorías de Accesibilidad Automatizadas

#### **Lighthouse** ⭐ OBLIGATORIO

- 🔗 Integrado en Chrome DevTools
- **Función:** Auditoria completa de accesibilidad
- **Cómo usar:**
  1. Abre tu página en Chrome
  2. Presiona F12 (DevTools)
  3. Ve a la pestaña "Lighthouse"
  4. Marca solo "Accessibility"
  5. Click en "Analyze page load"
- **Objetivo:** Puntuación 90-100
- **Qué evalúa:**
  - Contraste de colores
  - Etiquetas ARIA
  - Orden de encabezados
  - Nombres accesibles
  - Navegación por teclado
- **Precio:** Gratis (incluido en Chrome)

#### **axe DevTools** ⭐ RECOMENDADO

- 🔗 https://www.deque.com/axe/devtools/
- **Función:** Extension de navegador para testing de accesibilidad
- **Cómo usar:**
  1. Instala la extensión en Chrome/Firefox
  2. Abre DevTools → Pestaña "axe DevTools"
  3. Click en "Scan ALL of my page"
- **Ventaja:** Explicaciones detalladas de cada problema
- **Precio:** Gratis (versión básica)

#### **WAVE** ⭐ RECOMENDADO

- 🔗 https://wave.webaim.org/
- **Función:** Evaluador visual de accesibilidad
- **Cómo usar:**
  - **Opción 1:** Web directa (introduce URL)
  - **Opción 2:** Extensión de navegador
- **Ventaja:** Visualiza problemas directamente en la página
- **Qué muestra:**
  - Iconos verdes: características accesibles
  - Iconos rojos: errores
  - Iconos amarillos: warnings
- **Precio:** Gratis

### 3. Contraste de Colores

#### **WebAIM Contrast Checker** ⭐ OBLIGATORIO

- 🔗 https://webaim.org/resources/contrastchecker/
- **Función:** Verifica el ratio de contraste entre dos colores
- **Cómo usar:**
  1. Introduce color de texto (hexadecimal)
  2. Introduce color de fondo
  3. Ve los resultados instantáneos
- **Ratios requeridos:**
  - Texto normal: 4.5:1 (AA) o 7:1 (AAA)
  - Texto grande: 3:1 (AA) o 4.5:1 (AAA)
- **Precio:** Gratis

#### **Color Contrast Analyzer (CCA)**

- 🔗 https://www.tpgi.com/color-contrast-checker/
- **Función:** Aplicación desktop para verificar contraste
- **Ventaja:** Permite usar cuentagotas para capturar colores de pantalla
- **Precio:** Gratis

#### **Accessible Colors**

- 🔗 https://accessible-colors.com/
- **Función:** Sugiere colores alternativos si el contraste no pasa
- **Precio:** Gratis

### 4. Lectores de Pantalla

#### **NVDA (Windows)** ⭐ RECOMENDADO

- 🔗 https://www.nvaccess.org/download/
- **Función:** Lector de pantalla gratuito para Windows
- **Cómo usar:**
  1. Descarga e instala
  2. Ejecútalo (se inicia hablando)
  3. Navega tu página con Tab
  4. Escucha lo que anuncia
- **Comandos básicos:**
  - `Tab`: siguiente elemento enfocable
  - `Flechas`: leer línea por línea
  - `Insert + F7`: lista de elementos
  - `NVDA + Q`: salir de NVDA
- **Precio:** Gratis (donaciones bienvenidas)

#### **VoiceOver (Mac)** ⭐ RECOMENDADO

- 🔗 Integrado en macOS
- **Función:** Lector de pantalla nativo de Apple
- **Cómo activar:** `Cmd + F5` o `Cmd + Touch ID` (3 veces)
- **Comandos básicos:**
  - `VO`: Control + Option (abreviado como VO)
  - `VO + A`: Leer todo
  - `VO + →`: Siguiente elemento
  - `Tab`: siguiente campo de formulario
- **Precio:** Gratis (incluido en Mac)

#### **Orca (Linux)**

- 🔗 Preinstalado en Ubuntu/Gnome
- **Función:** Lector de pantalla para Linux
- **Cómo activar:** `Super + Alt + S`
- **Precio:** Gratis

#### **JAWS (Windows)** - Profesional

- 🔗 https://www.freedomscientific.com/products/software/jaws/
- **Función:** Lector de pantalla más usado profesionalmente
- **Nota:** Es de pago, pero tiene demostración de 40 minutos
- **Precio:** ~$1000 (licencia), demostración gratis

### 5. Navegación por Teclado

No requiere herramientas, solo tu teclado:

**Teclas esenciales:**

- `Tab` → Siguiente elemento enfocable
- `Shift + Tab` → Elemento anterior
- `Enter` → Activar enlace/botón/submit
- `Barra espaciadora` → Checkbox/radio button
- `Flechas ↑↓` → Radio buttons/selects
- `Escape` → Cerrar modal/dropdown

**Protocolo de prueba:**

```
1. Recarga la página
2. NO uses el ratón
3. Navega solo con teclado
4. Verifica:
   ✓ Llegas a todos los campos
   ✓ El foco es visible
   ✓ El orden es lógico
   ✓ Puedes completar y enviar
```

### 6. Testing Multi-navegador

#### **BrowserStack** (Opcional)

- 🔗 https://www.browserstack.com/
- **Función:** Prueba tu página en múltiples navegadores/SO
- **Precio:** Gratis para uso limitado

#### **CrossBrowserTesting** (Opcional)

- 🔗 https://crossbrowsertesting.com/
- Similar a BrowserStack

---

## 📖 TUTORIALES Y GUÍAS

### Video Tutoriales

**🎥 "Formularios Accesibles" - A11ycasts (Google)**

- 🔗 https://www.youtube.com/watch?v=g2tzEil5TL0
- Duración: ~10 min
- Idioma: Inglés (subtítulos disponibles)

**🎥 "Screen Reader Basics" - WebAIM**

- 🔗 https://webaim.org/articles/screenreader_testing/
- Para entender cómo prueban usuarios reales

### Artículos Clave

**📄 "Creating Accessible Forms" - WebAIM**

- 🔗 https://webaim.org/techniques/forms/
- **Qué cubre:** Todo sobre formularios accesibles
- **Nivel:** Principiante-Intermedio

**📄 "Labelling Controls" - W3C**

- 🔗 https://www.w3.org/WAI/tutorials/forms/labels/
- **Qué cubre:** Cómo etiquetar correctamente

**📄 "Form Validation UX in HTML and CSS" - CSS-Tricks**

- 🔗 https://css-tricks.com/form-validation-ux-html-css/
- **Qué cubre:** Validación visual accesible

### Checklists

**✅ WebAIM Form Accessibility Checklist**

- 🔗 https://webaim.org/standards/wcag/checklist
- Checklist completo de WCAG 2.1

**✅ A11y Project Checklist**

- 🔗 https://www.a11yproject.com/checklist/
- Checklist visual e interactivo

---

## 🎨 INSPIRACIÓN Y EJEMPLOS

### Patrones de Formularios Accesibles

**GOV.UK Design System**

- 🔗 https://design-system.service.gov.uk/components/
- **Qué es:** Sistema de diseño del gobierno UK
- **Por qué es útil:** Ejemplos reales de formularios extremadamente accesibles
- **Qué ver:** Text input, Radio, Checkbox, Select, Error messages

**U.S. Web Design System**

- 🔗 https://designsystem.digital.gov/components/
- Similar al anterior, del gobierno de EEUU

**Deque Code Library**

- 🔗 https://dequeuniversity.com/library/
- Patrones de código accesible

### Páginas de Ejemplo

**🔗 WebAIM Form Examples**

- https://webaim.org/articles/forms/
- Formularios con código de ejemplo

---

## 🔍 EXTENSIONES DE NAVEGADOR ÚTILES

| Extensión                  | Función                   | Chrome | Firefox |
| -------------------------- | ------------------------- | ------ | ------- |
| **WAVE**                   | Evaluación visual         | ✅     | ✅      |
| **axe DevTools**           | Auditoría detallada       | ✅     | ✅      |
| **Lighthouse**             | Built-in Chrome           | ✅     | ❌      |
| **HeadingsMap**            | Estructura de encabezados | ✅     | ✅      |
| **Accessibility Insights** | Testing de Microsoft      | ✅     | ❌      |
| **Web Developer**          | Herramientas generales    | ✅     | ✅      |

---

## 📊 HERRAMIENTAS DE DOCUMENTACIÓN

### Para crear tus entregables:

**TESTING.md:**

- Usa capturas de pantalla de Lighthouse, W3C Validator
- Herramienta de capturas: Windows (Win+Shift+S), Mac (Cmd+Shift+4)

**REFLEXION.md:**

- Editor Markdown: VS Code, Typora, StackEdit
- Previsualización: En VS Code (Ctrl+Shift+V)

---

## 🆘 SOPORTE Y COMUNIDAD

### Foros y Comunidades

**Stack Overflow - [accessibility]**

- 🔗 https://stackoverflow.com/questions/tagged/accessibility
- Para dudas técnicas específicas

**WebAIM Discussion List**

- 🔗 https://webaim.org/discussion/
- Comunidad de expertos en accesibilidad

**A11y Slack**

- 🔗 https://web-a11y.slack.com/
- Comunidad activa (requiere invitación)

### Preguntar al Instructor

Si algo no queda claro, pregunta. La accesibilidad es compleja y está bien tener dudas.

---

## 📱 APPS MÓVILES PARA TESTING

**Accessibility Scanner (Android)**

- 🔗 Google Play Store
- Escanea tu app/web en móvil

**VoiceOver (iOS)**

- Incorporado en iPhone/iPad
- Configuración → Accesibilidad → VoiceOver

---

## 🎯 ORDEN DE USO RECOMENDADO

Para este proyecto, usa las herramientas en este orden:

### Durante desarrollo:

1. **W3C Validator** → Después de completar cada fase
2. **Prueba de teclado** → Después de añadir nuevos campos
3. **Contraste de colores** → Al añadir cualquier color

### Testing final:

4. **Lighthouse** → Primera auditoría completa
5. **axe DevTools** → Segunda opinión y detalles
6. **WAVE** → Visualización de problemas
7. **NVDA/VoiceOver** → Prueba con lector de pantalla real
8. **W3C Validator** → Validación final

---

## 💡 CONSEJOS DE USO

### No te abrumes

No necesitas usar todas las herramientas al mismo tiempo. Las **OBLIGATORIAS** son suficientes para este proyecto.

### Herramientas automáticas ≠ 100% accesible

Las herramientas automáticas detectan ~30-40% de problemas de accesibilidad. El testing manual (teclado, lector de pantalla) es esencial.

### Prioriza

1. Validación HTML (W3C)
2. Lighthouse
3. Prueba de teclado
4. Lector de pantalla (si puedes)

### Documentación

Guarda capturas de pantalla de tus resultados de testing para TESTING.md.

---

## 🔖 MARCADORES RÁPIDOS

Guarda estos enlaces en tu navegador:

```
📌 Uso diario:
- https://validator.w3.org/
- https://webaim.org/resources/contrastchecker/

📌 Consulta:
- https://www.w3.org/WAI/WCAG21/quickref/
- https://developer.mozilla.org/es/docs/Web/Accessibility

📌 Inspiración:
- https://design-system.service.gov.uk/components/
```

---

## 📚 LECTURAS ADICIONALES (Opcional)

**"Inclusive Components" - Heydon Pickering**

- 🔗 https://inclusive-components.design/
- Componentes web inclusivos

**"WebAIM Articles"**

- 🔗 https://webaim.org/articles/
- Artículos sobre todos los aspectos de accesibilidad

**"The A11Y Project"**

- 🔗 https://www.a11yproject.com/
- Recursos comunitarios de accesibilidad

---

## ✅ CHECKLIST DE HERRAMIENTAS INSTALADAS

Antes de empezar, verifica que tienes:

- [ ] Navegador moderno (Chrome o Firefox)
- [ ] Editor de código (VS Code, Sublime, etc.)
- [ ] NVDA instalado (Windows) o VoiceOver activable (Mac)
- [ ] Extensión WAVE o axe DevTools
- [ ] Marcadores guardados de herramientas web

---

**¿Listo para testear? Vuelve a AGENT.md y continúa con la FASE 5.**

_¡Estas herramientas son tus aliadas! 🛠️_
