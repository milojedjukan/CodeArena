# CodeArena

A microservices-based online coding and judge platform inspired by LeetCode, built with .NET. Users can browse algorithmic problems, write and submit solutions, receive automated grading in an isolated environment, and track their progress on a live leaderboard.

## Architecture & Microservices

The solution is structured as a distributed microservices architecture:

### Core Services
* **API Gateway** – Single entry point for all client requests, handling routing to the appropriate backend microservices.
* **Identity** – Manages user registration, authentication, and account management.
* **Problem Catalog** – Stores algorithmic problems, descriptions, difficulty levels, and test cases.
* **Submission** – Receives user code submissions, persists them, and stores evaluation results.
* **Judge** – Executes submitted code inside a sandboxed environment against problem test cases and determines correctness.

### Additional Services
* **Ranking** – Awards points for solved problems and maintains the global user leaderboard.
* **Notification** – Delivers real-time grading updates directly to the client UI without requiring a page refresh.

## Submission Workflow

1. A user selects a problem and submits their code via the frontend.
2. The **API Gateway** routes the request to the **Submission** service.
3. **Submission** saves the incoming code and triggers evaluation.
4. The **Judge** service runs the code in an isolated environment against the test cases from the **Problem Catalog**.
5. **Submission** records the final verdict, **Ranking** updates user points, and **Notification** pushes the result live to the user's screen.

## Project Structure

```text
CodeArena/
├── src/
│   ├── Services/
│   │   ├── ApiGateway/
│   │   ├── Identity/
│   │   ├── Judge/
│   │   ├── Notification/
│   │   ├── ProblemCatalog/
│   │   ├── Ranking/
│   │   └── Submission/
│   └── Frontend/
├── tests/
│   └── *.Tests/          # xUnit test projects for each microservice
└── infrastructure/       # Docker, orchestration, and deployment configs
```

## Getting Started

### Prerequisites
* [.NET SDK](https://microsoft.com)

### Build & Run
```bash
# Clone the repository
git clone <repository-url>
cd CodeArena

# Build the entire solution
dotnet build

# Run unit tests
dotnet test
```

## Team

* **Natalija Pavlićević** (`1106/2026`)
* **Milica Ristić** (`1108/2026`)
* **Filip Đurković** (`1095/2026`)
* **Miloje Đukanović** (`1071/2026`)
* **Tina Tomanović** (`1146/2026`)

