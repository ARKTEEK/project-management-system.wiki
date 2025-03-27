This is a project structure, I used for my system, I tried to follow Clean-Architecture design for this.
```text
project-root/
│
├── backend/
│   ├── api/
│   │   ├── controller/
│   │   ├── dto/
│   │   ├── entrypoint/
│   │   ├── filter/
│   │   ├── handler/
│   ├── application/
│   │   ├── mappers/
│   │   ├── services/
│   ├── common/
│   │   ├── enums/
│   │   ├── exception/
│   │   ├── utils/
│   ├── domain/
│   │   ├── model/
│   ├── infrastructure/
│   │   ├── config/
│   │   ├── provider/
│   │   ├── repository/
│   ├── main.java
│
├── frontend/
│   ├── components/
│   ├── core/
│   ├── layout/
│   ├── hooks/
│   ├── services/
│   ├── types/
│   ├── pages/
│   ├── router/
│   ├── main.tsx
│

```