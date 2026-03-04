# Fitness GraphQL API

A complete, simple GraphQL API for tracking users, fitness goals, workouts, exercises, and workout plans.

## Overview

This project provides an in-memory database built to satisfy a robust GraphQL schema. It uses **Apollo Server** to serve the API and offers standard operations (Queries and Mutations) to manage users, logged workouts, exercise repositories, and personalized workout plans over multiple weeks.

## Architecture

*   **GraphQL Engine:** Apollo Server 
*   **Data Storage:** Ephemeral, In-Memory Objects Arrays. Each time the server restarts, the database resets.

## Database Mock Structure
This codebase keeps sample records across a relational schema:

1.  **Users:** Tracks `name`, `email`, physical attributes, and `fitnessGoals`. Each user can have multiple Logged Workouts and Workout Plans.
2.  **Workouts:** Represents a single session logged by a User. Tracks total duration and total calories burned.
3.  **Exercises:** A master list of possible exercises available for logging and planning. Attributes include `muscleGroup` and `difficulty`.
4.  **WorkoutExercises:** A junction table that pairs specific Exercises within a Workout context. It records granular details like `sets`, `reps`, and `weight` lifted.
5.  **WorkoutPlans:** A multi-week roadmap for fitness goals, assigned to a specific user.
6.  **PlanDays:** An individual day belonging to a WorkoutPlan specifying which exercises to do on that specific day.

---

## GraphQL Schema

### 1. Object Types

The API data models map exactly to queryable structures. Type relations are seamlessly handled via Resolvers.

*   `User`: Retrieves user details and deeply resolves their historical `workouts`.
*   `Workout`: Retrieves workout dates, durations, and deeply resolves nested `WorkoutExercise`s (incorporating reps/sets logs).
*   `Exercise`: Global master list records (e.g. "Bench Press").
*   `WorkoutExercise`: Ties an execution metric (`sets`, `reps`, `weight`) to the parent `Exercise`. 
*   `WorkoutPlan`: Spans multi-week goals and resolves individual `days` representing the split plan.
*   `PlanDay`: A single workout day inside a plan, mapping to multiple assigned `Exercises`. *(Note: demo resolves all chest exercises by default)*

### 2. Supported Queries

The following queries fetch data from our in-memory tables:

| Query Type | Description |
| :--- | :--- |
| `user(id: ID!)` | Fetches a User by their ID along with their respective parsed `workouts`. |
| `workout(id: ID!)` | Fetches a Workout session by ID and resolves the specific exercises chained to it. |
| `workoutPlans(userId: ID!)` | Fetches all fitness plans designed for a specific user ID. |

**Example Query:**
```graphql
# Fetch user Details, historical workouts, and the specific exercises done in each workout
query {
  user(id: 1) {
    name
    workouts {
      date
      durationMinutes
      caloriesBurned
      exercises {
        exercise { name, muscleGroup }
        sets
        reps
        weight
      }
    }
  }
}
```

### 3. Supported Mutations

| Mutation Type | Variables/Input | Description |
| :--- | :--- | :--- |
| `createWorkout` | `CreateWorkoutInput` | Simulates a logged workout session. Will iterate through array entries and attach new DB properties. Returns `CreateWorkoutPayload`. |
| `createPlan` | `CreatePlanInput` | Attaches a broad weekly plan to a user. It injects a new Plan and multiple nested Days implicitly. |

**Example Mutation:**
```graphql
# Log a new workout with sets/reps
mutation {
  createWorkout(input: {
    userId: 1
    durationMinutes: 45
    exercises: [
      { exerciseId: 1, sets: 3, reps: 10, weight: 50 },
      { exerciseId: 2, sets: 3, reps: 12, weight: 30 }
    ]
  }) {
    workout {
      id
      caloriesBurned
    }
  }
}
```

---

## How It Works: Resolvers

Apollo Server utilizes resolvers to pull data for queries, mutations, and deeply nested types without mutating the global state or causing side-effects.

### Query Resolvers
The root resolvers act as entry points to the in-memory arrays (e.g., retrieving `User` 1). 
*   `user`: Uses `Array.find` to return a global user.
*   `workout`: Uses `Array.find` to return a logged session.

### Field Resolvers (Type Resolvers)
Type Resolvers elegantly connect relations so clients receive a continuous graph of data. E.g.: Instead of nesting workout logic in the parent query, we declare resolving types.
*   `User.workouts`: Grabs a parent user and maps the user's ID to filter our list of `workouts`.
*   `Workout.exercises`: Identifies mapped `workoutExercises` for a given `workoutId`, and subsequently deeply joins the actual `Exercise` objects so we can fetch "name" or "muscleGroup" cleanly.

## Running the Application

1. Open your terminal in the root folder.
2. Run `npm install` to load Apollo dependencies.
3. Run `npm start`.
4. Open the Apollo Playground via browser (usually `http://localhost:4000/`) and test any query.
