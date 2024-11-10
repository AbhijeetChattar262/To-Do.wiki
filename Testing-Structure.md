```
.
├── jest.config.js
├── package-lock.json
├── package.json
├── prisma
│   ├── prisma-setup.ts
│   └── schema.prisma
├── prisma.config.ts
├── src
│   ├── constants
│   │   ├── auth
│   │   │   └── index.ts
│   │   ├── db
│   │   │   └── index.ts
│   │   ├── middleware
│   │   │   └── index.ts
│   │   └── todo
│   │       └── index.ts
│   ├── controller
│   │   ├── todo.controller.ts
│   │   └── user-auth.controller.ts
│   ├── db
│   │   ├── connect-db.ts
│   │   ├── db-managers
│   │   │   ├── todo.db-manager.ts
│   │   │   └── user-auth.db-manager.ts
│   │   └── mssql
│   │       └── prisma.adapter.ts
│   ├── middleware
│   │   └── auth.middlewares.ts
│   ├── router
│   │   ├── todo.router.ts
│   │   └── user-auth.router.ts
│   ├── server.ts
│   ├── services
│   │   ├── db-services
│   │   │   ├── todo.service.ts
│   │   │   └── user-auth.service.ts
│   │   ├── email.service.ts
│   │   ├── notification.service.ts
│   │   └── schedule.ts
│   └── types
│       └── db-types
│           └── index.ts
├── test
│   ├── unit
│   │   ├── services
│   │   │   ├── todo.service.test.ts
│   │   │   ├── user-auth.service.test.ts
│   │   │   ├── email.service.test.ts
│   │   │   └── notification.service.test.ts
│   │   ├── controllers
│   │   │   ├── todo.controller.test.ts
│   │   │   └── user-auth.controller.test.ts
│   │   ├── middleware
│   │   │   └── auth.middlewares.test.ts
│   │   ├── db
│   │   │   ├── todo.db-manager.test.ts
│   │   │   └── user-auth.db-manager.test.ts
│   ├── integration
│   │   ├── app.test.ts
│   │   └── db.test.ts
│   └── e2e
│       └── api.test.ts
└── tsconfig.json
```



## Unit Tests:

* services/todo.service.test.ts: Test individual methods in todo.service.ts.
* services/user-auth.service.test.ts: Test individual methods in user-auth.service.ts.
* services/email.service.test.ts: Test individual methods in email.service.ts.
* services/notification.service.test.ts: Test individual methods in notification.service.ts.
* controllers/todo.controller.test.ts: Test individual methods in todo.controller.ts.
* controllers/user-auth.controller.test.ts: Test individual methods in user-auth.controller.ts.
* middleware/auth.middlewares.test.ts: Test individual middleware functions in auth.middlewares.ts.
* db/todo.db-manager.test.ts: Test individual methods in todo.db-manager.ts.
* db/user-auth.db-manager.test.ts: Test individual methods in user-auth.db-manager.ts.

## Integration Tests:

* integration/app.test.ts: Test the interaction between different modules and services.
* integration/db.test.ts: Test database interactions.
## End-to-End (E2E) Tests:

* e2e/api.test.ts: Test the entire application flow from start to finish.

