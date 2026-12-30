# WECOM · Backend

Espacio reservado para la API del proyecto WECOM · Veloza.

Hoy la aplicación es **100% frontend** (persistencia local con IndexedDB/Dexie), por lo que
esta carpeta contiene únicamente la **estructura base**. El stack todavía no está definido.

## Estructura prevista

```
backend/
├── src/
│   ├── config/        # Configuración (env, DB, constantes)
│   ├── controllers/   # Lógica de entrada de cada endpoint
│   ├── routes/        # Definición de rutas de la API
│   ├── services/      # Lógica de negocio y acceso a datos
│   ├── models/        # Modelos / esquemas de la base de datos
│   ├── middleware/    # Auth, validación, rate-limit, errores
│   ├── utils/         # Helpers compartidos del backend
│   └── types/         # Tipos e interfaces del backend
├── tests/             # Pruebas de la API
└── .env.example       # Variables de entorno de ejemplo
```

## Próximos pasos

1. Elegir el stack (recomendado: Node.js + Express/Fastify + TypeScript).
2. Crear el `package.json` e instalar dependencias.
3. Exponer un endpoint `GET /health` como smoke test.
4. Integrar con `frontend/` consumiendo la API (ver `frontend/src/services/httpClient.ts`).
