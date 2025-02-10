Building a TV Show Portal using [TV Maze API](https://tvmaze.com/api). The current architecture is below:

```mermaid
graph TD;
    A[User] -->|Requests| B[.NET 8 MVC Application];
    B -->|HttpClient| C[TVMaze API];
    C -->|Response| B;
    B -->|HTML Response| A;
```

The sequence diagram is below:

```mermaid
sequenceDiagram
    participant User
    participant MVCApp as .NET 8 MVC App
    participant TVMazeAPI as TVMaze API

    User->>MVCApp: Request TV Show Details
    MVCApp->>TVMazeAPI: Call TVMaze API using HttpClient
    TVMazeAPI-->>MVCApp: Return TV Show Data
    MVCApp-->>User: Render HTML Page with Data
```
