Spring Data JPA played a crucial role in simplifying the database operations for the project. It allowed me to focus on the application's core logic while handling most of the complex database interactions. By using repositories and the automatic query generation feature, it reduced the need for boilerplate code and allowed me to easily manage entities in the database.

### User Model
```TS
@Entity
@Table(name = "users")
public class User {

  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  private Long id;

  @Column(nullable = false, unique = true)
  private String email;

  @Column(nullable = false)
  private String password;

  @Enumerated(EnumType.STRING)
  private Role role;

  // Getters and Setters
}
```

The `@Entity` annotation shows that this class is a JPA entity, while `@Id` and `@GeneratedValue` specify the primary key and its generation strategy. The `@Column` annotation ensures that the fields are mapped correctly to the database columns.

---

### User Repository
The `UserRepository extends JpaRepository`, which provides several pre-built methods to interact with the database. These methods include basic CRUD operations like save, findById, delete, and others. By extending JpaRepository, Spring Data JPA automatically generates the necessary SQL queries based on method names.
```TS
public interface UserRepository extends JpaRepository<User, Long> {

  // Custom method to find user by email
  Optional<User> findByEmail(String email);

  // Custom query using JPQL (Java Persistence Query Language)
  @Query("SELECT u FROM User u WHERE u.email = :email")
  Optional<User> findUserByEmail(@Param("email") String email);
}
```

---

### User Service
The UserService class contains the business logic for managing users. In the Project Management System, this service handles operations such as user creation, updates, retrieval, and deletion. Each method in the service corresponds to a specific task and delegates the actual database operations to the UserRepository.
```TS
@Service
public class UserService {

  private final UserRepository userRepository;

  // Constructor injection of the repository
  public UserService(UserRepository userRepository) {
      this.userRepository = userRepository;
  }

  // Retrieve a user by email from the database
  function getUserByEmail(email: String) -> User:
      user = userRepository.findByEmail(email)
      if user is null:
          throw new Exception("User not found")
      return user

  // Save a new user to the database
  function saveUser(user: User) -> User:
      return userRepository.save(user)

  // Update an existing user
  function updateUser(user: User) -> User:
      return userRepository.save(user)

  // Delete a user by ID
  function deleteUser(userId: Long) -> void:
      userRepository.deleteById(userId)
}
```

### User Mapper Example
For mappings between models and dtos I used a [MapStruct](https://mapstruct.org/) dependency, which removed a lot of boilerplate code.
```Java
// Define a mapping interface to convert between User entities and UserDto objects
@Mapper(componentModel = "spring")
public interface User {
    @Mapping(source = "displayName", target = "userName")
    UserDto userToUserDto(User car);
}
```
`@Mapping` annotation specifies how fields between the source object and target object should be mapped. `@Mapper(componentModel = "spring")` annotation is used to generate a Spring Bean, so we don't have to manually instantiate the implementation of the interface.

---
