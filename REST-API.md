One of the most important parts of the system was designing and implementing the REST API to handle communication between the frontend and the backend.
## Client-Server Communication
In the Project Management System, the frontend and backend communicate via HTTP requests using a RESTful API. The frontend sends requests to the backend, which processes them and responds with the relevant data.

For example, when a user creates a project, the frontend sends a **POST** request to the `/projects` endpoint, including a JSON payload with project details. The backend processes the request, stores the project in the database, and responds with the created project data or an appropriate status message.

### Frontend Pseudo-Code
```TS
FUNCTION getById(id: INTEGER) RETURNS ProjectDto
  TRY
    response = axiosInstance.GET("/projects/" + id)
    RETURN ResponseUtils.handleResponse(response.data)
  CATCH error
    ResponseUtils.handleError(error)
    RETURN EMPTY ProjectDto

FUNCTION create(data: CreateProjectDto) RETURNS ProjectDto
  TRY
    response = axiosInstance.POST("/projects", data)
    RETURN ResponseUtils.handleResponse(response.data)
  CATCH error
    ResponseUtils.handleError(error)
    RETURN EMPTY ProjectDto
```
### Backend Pseudo-Code
```TS
ANNOTATION @RestController
ANNOTATION @RequestMapping("/projects")
CLASS ProjectController

  PRIVATE projectService: ProjectService

  FUNCTION getProjectById(id: INTEGER) RETURNS ProjectDto
    ANNOTATION @GetMapping("/{id}")
    RETURN projectService.getById(id)

  FUNCTION createProject(data: CreateProjectDto) RETURNS ProjectDto
    ANNOTATION @PostMapping("")
    RETURN projectService.create(data)
```