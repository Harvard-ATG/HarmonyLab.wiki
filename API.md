### Exercises

```POST /exercise```

**Request:**
- Creates a new exercise.
- Parameters:
    - exercise_data (required): JSON containing exercise
    - course_id (required): the course to associate the exercise with

**Response:**
- An object containing status, exercise_id, exercise_url

```GET /exercise```

**Request:**
- Returns a list of exercises.
- Parameters:
    - course_id (optional): filters the list to the course
    - group_name (optional): filters the list to the group name
    - exercise_name (optional): filters the list to the exercise name

**Response:**
- An array of exercises

```PUT /exercise```

**Request:**
- Updates a single exercise
- Parameters:
    - group_name (required)
    - exercise_name (required)
    - course_id (required)

**Response:**
- An object containing the status, and exercise_data

```DELETE /exercise```

**Request:**
- Deletes a single exercise
- Parameters:
    - group_name (required)
    - exercise_name (required)
    - course_id (required)

**Response:**
- An object containing the status, and exercise_data

