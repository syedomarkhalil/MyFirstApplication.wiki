# TV Show Portal – Home

## **Overview**  
Welcome to the **TV Show Portal**, a web application built using **.NET 8 MVC** that allows users to search and explore TV shows. The portal fetches real-time TV show data from the [TVMaze API](https://www.tvmaze.com/api) and presents it in an intuitive interface.

## **Features**  
- 📜 **Show Details** – View show descriptions, cast, schedules, and ratings. **See which one is missing**
- 🔍 **Search for TV Shows** – Find detailed information about your favorite shows. **Plan to add this feature**  
- 🎭 **Genre & Category Filters** – Browse shows based on genres and categories. **Plan to add this feature**  
- ⭐ **User Ratings & Reviews** Allow users to rate and review shows.   **Plan to add this feature**
- 📅 **Episode Guide** Display upcoming and past episodes. **Plan to add this feature**

## **Architecture**  
The portal follows a **Monolithic Architecture**, to keep things simple for a start:  
1. **TV Show Service** – Handles all interactions with the TVMaze API get the responses.  
2. **MVC App** – Provides the user interface and communicates with the TV Show Service.

## **Technology Stack**  
- **Backend**: .NET 8 MVC, C#, ASP.NET Core  
- **Frontend**: Razor Views
- **API Integration**: TVMaze API  
- **Database**: SQL Server **(Future enhancement)**
- **Hosting**: Azure **(Future enhancement to deploy application)**

## **Getting Started**  
1. Clone the repository.  
2. Set up the **TV Show Service** and configure API keys.  
3. Run the MVC application.  
4. Access the portal at `http://localhost:5000`.  

**Modify the above as needed**

## Current Architecture

A single MVC application directly calls the TVMaze API using a named HttpClient. The frontend and backend logic are coupled within the same application.

### Architecture Diagram
#
The following diagram shows the current architecture of the application.

```mermaid
graph TD;
    A[User] -->|Requests| B[MVC Application];
    B -->|HttpClient| C[TVMaze API];
    C -->|Response| B;
    B -->|HTML Response| A;
```

### Sequence Diagram
#
```mermaid
sequenceDiagram
    participant User
    participant MVCApp as MVC App
    participant TVMazeAPI as TVMaze API

    User->>MVCApp: Request TV Show Details
    MVCApp->>TVMazeAPI: Call TVMaze API using HttpClient
    TVMazeAPI-->>MVCApp: Return TV Show Data
    MVCApp-->>User: Render HTML Page with Data
```

## Future Architecture

- TV Show Service: A separate microservice should handle API calls to TVMaze, caches data if needed, and processes responses.
- MVC App: No direct dependency on TVMaze API. It consumes data from the TV Show Service via REST API.
- Scalability: Multiple microservices (e.g., User Management, Notifications) can be added independently later. **Future Work**

### Architecture Diagram
#
```mermaid
graph TD;
    A[User] -->|Requests| B[MVC Application];
    B -->|REST API Calls| D[TV Show Microservice];
    D -->|HttpClient| C[TVMaze API];
    C -->|Response| D;
    D -->|Processed Response| B;
    B -->|HTML Response| A;
```

### Sequence Diagram
#
```mermaid
sequenceDiagram
    participant User
    participant MVCApp as MVC App
    participant TVShowService as TV Show Microservice
    participant TVMazeAPI as TVMaze API

    User->>MVCApp: Request TV Show Details
    MVCApp->>TVShowService: Request TV Show Data
    TVShowService->>TVMazeAPI: Fetch TV Show Data
    TVMazeAPI-->>TVShowService: Return TV Show Data
    TVShowService-->>MVCApp: Return Processed Data
    MVCApp-->>User: Render HTML Page with Data
```

## Key Benefits of Microservices Architecture
- Decoupling: The MVC application does not directly depend on TVMaze API.
- Scalability: The TV Show Service can scale independently.
- Caching & Optimizations: The TV Show Service can cache data to reduce external API calls.
- Extendibility: More microservices (e.g., User Management, Notifications) can be added later.