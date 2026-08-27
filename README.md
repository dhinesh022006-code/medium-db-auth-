# medium-db-auth-medium-db-auth/
│
├── src/main/java/com/example/medium/
│
│   ├── MediumApplication.java
│   │
│   ├── controller/
│   │   ├── AuthController.java
│   │   ├── SettingsController.java
│   │   ├── MembershipController.java
│   │   └── AdminController.java
│   │
│   ├── entity/
│   │   ├── User.java
│   │   ├── EmailVerification.java
│   │   ├── UserSettings.java
│   │   └── Membership.java
│   │
│   ├── repository/
│   │   ├── UserRepository.java
│   │   ├── EmailVerificationRepository.java
│   │   ├── UserSettingsRepository.java
│   │   └── MembershipRepository.java
│   │
│   ├── service/
│   │   └── AuthService.java
│   │
│   └── dto/
│       ├── RegisterRequest.java
│       └── LoginRequest.java
│
├── src/main/resources/
│   └── application.properties
│
├── database/
│   └── schema.sql
│
├── README.md
├── .gitignore
└── pom.xml