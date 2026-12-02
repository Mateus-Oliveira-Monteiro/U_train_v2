# 🏋️ U-Train — Android workout app

An Android app for **students and personal trainers** to build and follow workout plans. Version 2 adds **Firebase authentication**, student records in **Firestore**, local persistence with **Room** and an exercise catalog fetched from the public **Wger API** via **Retrofit**.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20Auth%20%2B%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Room](https://img.shields.io/badge/Room-SQLite-4285F4)
![Retrofit](https://img.shields.io/badge/Retrofit-Wger%20API-48B983)

📄 [Project documentation (Google Docs, in Portuguese)](https://docs.google.com/document/d/1ydXdu1GTUevtnLdOYo8bkMAjRQyXn6GpZxvUo5MoHhw/edit?usp=sharing) · Version 1: [folder in the academic portfolio](https://github.com/Mateus-Oliveira-Monteiro/Federal-Institute/tree/main/06-desenvolvimento-mobile/u-train-v1)

## Architecture

```mermaid
flowchart LR
    subgraph App["Android app (Java)"]
        UI["Activities<br/>Login · Home · Workout plans · Execution<br/>Students · Favorites · Muscles"]
        RA["RecyclerView Adapters"]
        R["Room<br/>AppDatabase · PlanilhaDao · ExercicioDao"]
        RF["Retrofit<br/>WgerApiService"]
        FB["Firebase SDK"]
    end
    UI --> RA
    UI <--> R
    UI --> RF -- "GET /exercise · /exerciseinfo/{id} · /muscle" --> W[("Wger API")]
    UI --> FB --> A[("Firebase Auth")]
    FB --> F[("Cloud Firestore<br/>students")]
```

## Navigation

```mermaid
flowchart LR
    L[Login] --> H[Home]
    L --> RG[Sign up]
    H --> P[Workout plans] --> E[Workout execution]
    P --> AE[Add exercise]
    H --> MG[Muscle groups] --> EL[Exercises from the Wger API]
    H --> AL[Students] --> FA[Student form]
    H --> FV[Favorites]
    EL -. share .-> S((ShareUtils))
```

## How to run

1. Open the project in **Android Studio** and wait for the Gradle sync.
2. Create your own Firebase project (Authentication + Firestore) and replace `app/google-services.json` with its configuration file.
3. Run it on an emulator or device (`Run ▶`).

## Team

[Mateus Monteiro](https://github.com/Mateus-Oliveira-Monteiro) · Arielce Júnior · [Endrio Emanuel](https://github.com/Dryzin) · [Leonardo Brandão](https://github.com/LeonardoBrandao01)

---

## 📦 Retrofit in the project

**Retrofit** is a type-safe HTTP client library for Android, used here to make consuming the Wger REST API easier.

### Retrofit:

- Defines endpoints as Java interfaces (`@GET`, `@Query`, `@Path`)
- Asynchronous by default (doesn't block the UI)
- Automatic JSON-to-Java conversion (via GSON)
- Support for interceptors and error handling

### 📄 Dependencies in `build.gradle` (app module):

```gradle
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
```

## 🌐 Wger API endpoints used

| Endpoint                  | Description                                               |
| ------------------------- | --------------------------------------------------------- |
| `GET /exercise/`          | Paginated list of exercises                               |
| `GET /exerciseinfo/{id}/` | Full exercise details with translations                   |
| `GET /muscle/`            | List of muscle groups for mapping                         |

---

## Integration structure

### Interface: `WgerApiService.java`

Defines the HTTP request methods (e.g. `getExercises()`, `getExerciseById()`).

### Retrofit client: `RetrofitClient.java`

Creates a singleton instance configured with:

* The API base URL: `https://wger.de/api/v2/`
* The GSON converter

### Data models (`model/`)

Classes that mirror the JSON structure:

* `Exercise.java`, `ExerciseResponse.java`
* `ExerciseInfo.java`, `Translation.java`
* `Muscle.java`, `MuscleResponse.java`

### Activities:

#### `MuscleGroupSelectionActivity.java`

* Shows the muscle group buttons.
* Sends the ID via `Intent` to the next Activity.

#### `ExerciseListActivity.java`

* Receives the selected muscle's ID.
* Calls `getExercises()` and filters locally by muscle (`muscles`, `muscles_secondary`).
* For each filtered exercise, calls `getExerciseById(id)` to get the translated name/description.
* Fills a `RecyclerView` with `Exercicio` objects.

---

## 🔁 Reusing existing components

### `planilhas/Exercicio.java`

* Receives API data mapped to the existing model (ID, name, description).

### `planilhas/ExercicioAdapter.java`

* Used to display the list in the `RecyclerView`.
* No structural changes were needed; only the data fed into it was adapted.

## 🔗 Reference

* [Wger API Documentation](https://wger.de/api/v2/)
