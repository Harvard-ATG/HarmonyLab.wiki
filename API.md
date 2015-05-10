### Exercises

```POST /exercise```

**Request:**
- Creates a new exercise.
- Parameters:
    - exercise_data (required): JSON containing exercise
    - course_id (optional): the course to associate the exercise with

**Response:**
- An object containing status, exercise_id, exercise_url

```GET /exercise```

**Request:**
- Returns a list of exercises.
- Parameters:
    - course_id (optional): filters the list to the course
    - group_name (optional): filters the list to the group name

**Response:**
- An array of exercises

```GET /exercise/:exercise_id```

**Request:**
- Returns a single exercise
- Parameters: None

**Response:**
- An object containing the exercise data

```PUT or POST /exercise/:exercise_id```

**Request:**
- Updates a single exercise
- Parameters: None

**Response:**
- An object containing the status, and exercise_data

