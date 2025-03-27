This is a project structure, I used for my system, I tried to follow Clean-Architecture design for this.
```text
project-root/
│
├── backend/
│   ├── core/
│   │   ├── api/
│   │   │   ├── controller/
│   │   │   ├── dto/
│   │   │   ├── entrypoint/
│   │   │   ├── filter/
│   │   │   ├── handler/
│   │   ├── application/
│   │   │   ├── mappers/
│   │   │   ├── services/
│   │   ├── common/
│   │   │   ├── enums/
│   │   │   ├── exception/
│   │   │   ├── utils/
│   │   ├── domain/
│   │   │   ├── model/
│   │   ├── infrastructure/
│   │   │   ├── config/
│   │   │   ├── provider/
│   │   │   ├── repository/
│   │
│   ├── modules/
│   │   ├── project-management/
│   │   │   ├── api/
│   │   │   │   ├── controller/
│   │   │   │   ├── dto/
│   │   │   │   ├── entrypoint/
│   │   │   │   ├── filter/
│   │   │   │   ├── handler/
│   │   │   ├── application/
│   │   │   │   ├── mappers/
│   │   │   │   ├── services/
│   │   │   ├── common/
│   │   │   │   ├── enums/
│   │   │   │   ├── exception/
│   │   │   │   ├── utils/
│   │   │   ├── domain/
│   │   │   │   ├── model/
│   │   │   ├── infrastructure/
│   │   │   │   ├── config/
│   │   │   │   ├── provider/
│   │   │   │   ├── repository/
│   │
│   ├── main.java
│
├── frontend/
│   ├── components/
│   ├── core/
│   ├── layout/
│   ├── modules/
│   │   ├── project-management/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── pages/
│   │   │   ├── services/
│   │   │   ├── types/
│   ├── pages/
│   ├── router/
│   ├── main.tsx
│

```