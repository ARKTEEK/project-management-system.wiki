Spring Data JPA played a crucial role in simplifying the database operations for the project. It allowed me to focus on the application's core logic while handling most of the complex database interactions. By using repositories and the automatic query generation feature, it reduced the need for boilerplate code and allowed me to easily manage entities in the database.

### User Model
```TS
ANNOTATION Entity
ANNOTATION TABLE "users"
CLASS User

  ANNOTATION Id
  ANNOTATION GeneratedValue(strategy = GenerationType.IDENTITY)
  ATTRIBUTE id: LONG
    AUTO_INCREMENT

  ANNOTATION Column(nullable = false, unique = true)
  ATTRIBUTE email: STRING
  
  ANNOTATION Column(nullable = false)
  ATTRIBUTE password: STRING

  ANNOTATION Column(nullable = false)
  ATTRIBUTE role: ENUM(Role)
```

The `@Entity` annotation shows that this class is a JPA entity, while `@Id` and `@GeneratedValue` specify the primary key and its generation strategy. The `@Column` annotation ensures that the fields are mapped correctly to the database columns.

---

### User Repository
The `UserRepository extends JpaRepository`, which provides several pre-built methods to interact with the database. These methods include basic CRUD operations like save, findById, delete, and others. By extending JpaRepository, Spring Data JPA automatically generates the necessary SQL queries based on method names.
```TS
ANNOTATION Repository
INTERFACE UserRepository EXTENDS JpaRepository<User, LONG>

  // Find user by email
  FUNCTION findByEmail(email: STRING) RETURNS OPTIONAL<User>

  // Custom JPQL query to find user by email
  QUERY "SELECT u FROM User u WHERE u.email = :email"
  FUNCTION findUserByEmail(email: STRING) RETURNS OPTIONAL<User>
```

---

### User Service
The UserService class contains the business logic for managing users. In the Project Management System, this service handles operations such as user creation, updates, retrieval, and deletion. Each method in the service corresponds to a specific task and delegates the actual database operations to the UserRepository.
```TS
// User Service Class
SERVICE UserService
  PRIVATE userRepository: UserRepository

  // Constructor to inject UserRepository
  FUNCTION UserService(userRepository: UserRepository)
    SET this.userRepository = userRepository

  // Retrieve a user by email
  FUNCTION getUserByEmail(email: STRING) RETURNS User
    user = userRepository.findByEmail(email)
    IF user IS NULL
      THROW Exception("User not found")
    RETURN user

  // Save a new user
  FUNCTION saveUser(user: User) RETURNS User
    RETURN userRepository.save(user)

  // Update an existing user
  FUNCTION updateUser(user: User) RETURNS User
    RETURN userRepository.save(user)

  // Delete a user by ID
  FUNCTION deleteUser(userId: LONG) RETURNS VOID
    userRepository.deleteById(userId)
}
```

### User Mapper Example
For mappings between models and dtos I used a [MapStruct](https://mapstruct.org/) dependency, which removed a lot of boilerplate code.
```TS
// Mapper Interface to Convert User to UserDto
ANNOTATION Mapper(componentModel = "spring")
INTERFACE UserMapper

  // Map User entity to UserDto with attribute mapping
  ANNOTATION Mapping(source "displayName", target "userName")
  FUNCTION userToUserDto(user: User) RETURNS UserDto
    
```
`@Mapping` annotation specifies how fields between the source object and target object should be mapped. `@Mapper(componentModel = "spring")` annotation is used to generate a Spring Bean, so we don't have to manually instantiate the implementation of the interface.

---
