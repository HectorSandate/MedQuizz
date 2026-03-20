# 🎓 MedQuiz — Repaso Clínico Interactivo

App web tipo Kahoot para repaso de materias médicas. Actualmente incluye **ORL (Otorrinolaringología)** con 5 quizzes y más de 60 preguntas basadas en las diapositivas del repaso de la Unidad 1.

## ✨ Características

- 🎮 **Modo Kahoot** — Preguntas con temporizador (20 segundos), puntaje por velocidad y precisión
- 📚 **Multi-materia** — Agrega tantas materias y quizzes como quieras
- 💾 **Persistencia** — Todo se guarda en localStorage del navegador
- ⚙️ **Panel de administración** — Agrega, edita y elimina materias, quizzes y preguntas
- 📋 **Revisión post-quiz** — Ve qué preguntas fallaste y las respuestas correctas
- 🎉 **Animaciones y confetti** — Celebración al obtener buenas calificaciones

## 📚 Contenido ORL incluido

| Quiz | Preguntas |
|------|-----------|
| Vértigo y Trastornos Vestibulares (VPPB, Meniere, Neuritis) | 13 |
| Neoplasias del Oído (Schwannoma, Paraganglioma, CA Epidermoide) | 11 |
| Infecciones y Patología (Otitis, Otomicosis, Mastoiditis) | 11 |
| Parálisis Facial y Traumatismos (Bell, Ramsay Hunt, Trauma Acústico) | 11 |
| Auxiliares Diagnósticos (Weber, Rinné, Timpanometría, Presbiacusia) | 11 |

## 🚀 Deploy en GitHub Pages

1. Crea un repositorio en GitHub (ej. `medquiz`)
2. Sube el archivo `index.html`
3. Ve a **Settings → Pages**
4. Selecciona **Deploy from branch → main → / (root)**
5. ¡Listo! Tu app estará en `https://tuusuario.github.io/medquiz`

### Comandos rápidos con Git:

```bash
git init
git add index.html README.md
git commit -m "feat: MedQuiz ORL app"
git branch -M main
git remote add origin https://github.com/TUUSUARIO/medquiz.git
git push -u origin main
```

## 💡 Cómo agregar contenido

1. Abre la app y presiona **⚙ Gestionar Materias**
2. En la pestaña **Materias** → Agrega una nueva materia
3. En la pestaña **Quizzes** → Agrega un quiz a esa materia
4. En la pestaña **Preguntas** → Agrega preguntas al quiz
5. ¡Todo se guarda automáticamente!

## 🎯 Sistema de puntaje

- **Respuesta correcta base:** 100 puntos
- **Bonus por velocidad:** hasta +100 puntos (5 pts por segundo restante)
- **Máximo por pregunta:** 200 puntos
- **Respuesta incorrecta:** 0 puntos

---

> Hecho con ❤️ para repasos de ORL — Marzo 2026
