# ci-cd-web

![CI](https://github.com/abdellahzerouali/ci-cd-web/actions/workflows/ci-cd.yml/badge.svg)

Web estática de demostración con tests de Jest, integración continua con GitHub Actions y despliegue automático en GitHub Pages.

🌐 Web publicada: https://abdellahzerouali.github.io/ci-cd-web/

## Estructura del proyecto

```
ci-cd-web/
├── src/                      # Código de la web (index.html, styles.css, app.js)
├── tests/                    # Tests de Jest
├── package.json              # Dependencias y scripts (test, build)
└── .github/workflows/
    └── ci-cd.yml             # Pipeline de CI/CD
```

## Cómo desarrollar

```bash
npm install     # instala las dependencias
npm test        # ejecuta los tests con Jest
npm run build   # copia src/ a dist/
```

## Flujo de trabajo

1. Crea una rama por tarea (por ejemplo `docs/readme`).
2. Haz commit y push de la rama.
3. Abre una Pull Request hacia `main`.
4. Espera a que la CI esté en verde.
5. Haz merge de la PR.
6. El despliegue en GitHub Pages es automático tras el merge.

La rama `main` está protegida con un ruleset: la PR es obligatoria y el check `ci` es requerido para poder hacer merge.

El job `deploy` se omite en las PR a propósito: solo se ejecuta en los push a `main`, así una PR nunca publica la web.

## Troubleshooting

| Problema | Causa | Solución |
| --- | --- | --- |
| `El token '&&' no es un separador de instrucciones válido` | PowerShell 5.1 no admite `&&` | Usar Git Bash |
| `$'\302\226mkdir': command not found` | Carácter invisible colado al pegar | Escribir el comando a mano o pegar con el botón derecho |
| Avisos `Node.js 20 is deprecated` en Actions | Versiones antiguas de las actions (v4) | Actualizar a `checkout@v7`, `setup-node@v7`, `upload-pages-artifact@v5`, `configure-pages@v6` y `deploy-pages@v5` |
| `LF will be replaced by CRLF` al hacer `git add` | Windows convierte los saltos de línea | Es solo un aviso, se puede ignorar |
