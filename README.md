# 🏋️ U-Train — App Android de treinos

Aplicativo Android para **alunos e personal trainers** montarem e executarem planilhas de treino. A versão 2 adiciona **autenticação com Firebase**, cadastro de alunos no **Firestore**, persistência local com **Room** e um catálogo de exercícios buscado na **API pública Wger** via **Retrofit**.

![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase%20Auth%20%2B%20Firestore-FFCA28?logo=firebase&logoColor=black)
![Room](https://img.shields.io/badge/Room-SQLite-4285F4)
![Retrofit](https://img.shields.io/badge/Retrofit-API%20Wger-48B983)

📄 [Documentação do projeto (Google Docs)](https://docs.google.com/document/d/1ydXdu1GTUevtnLdOYo8bkMAjRQyXn6GpZxvUo5MoHhw/edit?usp=sharing) · Versão 1: [pasta no portfólio acadêmico](https://github.com/Mateus-Oliveira-Monteiro/Federal-Institute/tree/main/06-desenvolvimento-mobile/u-train-v1)

## Arquitetura

```mermaid
flowchart LR
    subgraph App["App Android (Java)"]
        UI["Activities<br/>Login · Home · Planilhas · Execução<br/>Alunos · Favoritos · Músculos"]
        RA["RecyclerView Adapters"]
        R["Room<br/>AppDatabase · PlanilhaDao · ExercicioDao"]
        RF["Retrofit<br/>WgerApiService"]
        FB["Firebase SDK"]
    end
    UI --> RA
    UI <--> R
    UI --> RF -- "GET /exercise · /exerciseinfo/{id} · /muscle" --> W[("API Wger")]
    UI --> FB --> A[("Firebase Auth")]
    FB --> F[("Cloud Firestore<br/>alunos")]
```

## Navegação

```mermaid
flowchart LR
    L[Login] --> H[Home]
    L --> RG[Cadastro]
    H --> P[Planilhas] --> E[Execução do treino]
    P --> AE[Adicionar exercício]
    H --> MG[Grupos musculares] --> EL[Exercícios da API Wger]
    H --> AL[Alunos] --> FA[Formulário do aluno]
    H --> FV[Favoritos]
    EL -. compartilhar .-> S((ShareUtils))
```

## Como executar

1. Abra o projeto no **Android Studio** e aguarde a sincronização do Gradle.
2. O `app/google-services.json` aponta para o projeto Firebase da equipe. Para usar o seu, substitua o arquivo pelo do seu projeto.
3. Execute em um emulador ou dispositivo (`Run ▶`).

## Equipe

[Mateus Monteiro](https://github.com/Mateus-Oliveira-Monteiro) · Arielce Júnior · [Endrio Emanuel](https://github.com/Dryzin) · [Leonardo Brandão](https://github.com/LeonardoBrandao01)

---

## 📦 Retrofit no Projeto

**Retrofit** é uma biblioteca HTTP client type-safe para Android, utilizada aqui para facilitar o consumo da API REST da Wger.

### Retrofit:

- Define endpoints como interfaces Java (`@GET`, `@Query`, `@Path`)
- Assíncrono por padrão (sem bloquear a UI)
- Conversão automática de JSON para objetos Java (via GSON)
- Suporte a interceptadores e tratamento de erros

### 📄 Dependências no `build.gradle` (Módulo App):

```gradle
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
```

## 🌐 Endpoints da API Wger Utilizados

| Endpoint                  | Descrição                                                 |
| ------------------------- | --------------------------------------------------------- |
| `GET /exercise/`          | Lista paginada de exercícios                              |
| `GET /exerciseinfo/{id}/` | Detalhes completos do exercício com traduções             |
| `GET /muscle/`            | Lista de grupos musculares para mapeamento                |

---

## Estrutura de Integração

### Interface: `WgerApiService.java`

Define métodos de requisição HTTP (ex: `getExercises()`, `getExerciseById()`).

### Cliente Retrofit: `RetrofitClient.java`

Cria uma instância singleton configurada com:

* URL base da API: `https://wger.de/api/v2/`
* Conversor GSON

### Modelos de Dados (`model/`)

Contêm classes que representam a estrutura JSON:

* `Exercise.java`, `ExerciseResponse.java`
* `ExerciseInfo.java`, `Translation.java`
* `Muscle.java`, `MuscleResponse.java`

### Activities:

#### `MuscleGroupSelectionActivity.java`

* Exibe botões de grupos musculares.
* Envia o ID via `Intent` para a próxima Activity.

#### `ExerciseListActivity.java`

* Recebe o ID do músculo selecionado.
* Chama `getExercises()` e filtra localmente pelos músculos (`muscles`, `muscles_secondary`).
* Para cada exercício filtrado, chama `getExerciseById(id)` para obter o nome/descrição traduzidos.
* Popula a lista com objetos `Exercicio` em um `RecyclerView`.

---

## 🔁 Reutilização de Componentes Existentes

### `planilhas/Exercicio.java`

* Recebe dados da API mapeados para o modelo existente (ID, nome, descrição).

### `planilhas/ExercicioAdapter.java`

* Usado para exibir a lista no `RecyclerView`.
* Nenhuma modificação estrutural foi necessária, apenas os dados alimentados foram adaptados.

## 🔗 Referência

* [Wger API Documentation](https://wger.de/api/v2/)
