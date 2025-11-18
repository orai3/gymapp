# Gym App - Workout Tracking System

A Laravel-based web application for tracking gym workouts and exercises with real-time notifications and user authentication.

## Features

### Core Functionality
- **User Authentication**: Secure registration, login, and logout system
- **Workout Management**: Create, edit, view, and delete workouts
- **Exercise Library**: Manage a personal library of exercises
- **Workout-Exercise Tracking**: Track sets, repetitions, weight, and units for each exercise in a workout
- **Workout Duplication**: Quickly duplicate existing workouts for reuse
- **Real-time Notifications**: Broadcasting system for workout events

### Security
- **Authorization Policies**: Role-based access control for workouts and exercises
- **Authenticated Routes**: Protected routes ensuring users can only access their own data
- **Policy Gates**:
  - Users can only edit/update/delete their own workouts
  - Users can only edit/update/delete their own exercises

## Application Structure

### Models
- **User** (`app/Models/User.php`): User authentication and profile management
- **Workout** (`app/Models/Workout.php`): Workout records with date tracking
- **Exercise** (`app/Models/Exercise.php`): Exercise definitions

### Relationships
- Users have many Workouts (one-to-many)
- Workouts have many Exercises through a pivot table (many-to-many)
- Pivot table stores: sets, repetitions, weight, unit, timestamps

### Controllers
- **WorkoutController**: CRUD operations for workouts, includes duplication feature
- **ExerciseController**: CRUD operations for exercises
- **RegisteredUserController**: User registration
- **SessionController**: User authentication (login/logout)
- **BroadcastController**: Real-time event broadcasting

### Events & Listeners
- **WorkoutRecorded Event**: Triggered when a workout is completed
- **SendWorkoutNotification Listener**: Handles notifications for workout events

## Routes

### Public Routes
- `/` - Welcome page
- `/about` - About page
- `/register` - User registration
- `/login` - User login

### Authenticated Routes

#### Exercises
- `GET /exercises` - List all exercises
- `GET /exercises/create` - Create exercise form
- `POST /exercises` - Store new exercise
- `GET /exercises/{exercise}/edit` - Edit exercise form
- `PATCH /exercises/{exercise}` - Update exercise
- `DELETE /exercises/{exercise}` - Delete exercise

#### Workouts
- `GET /workouts` - List all workouts
- `GET /workouts/create` - Create workout form
- `POST /workouts` - Store new workout
- `GET /workouts/{workout}` - View single workout
- `GET /workouts/{workout}/edit` - Edit workout form
- `PATCH /workouts/{workout}` - Update workout
- `DELETE /workouts/{workout}` - Delete workout
- `POST /workouts/{workout}/duplicate` - Duplicate existing workout

#### Broadcasting
- `GET /broadcasts` - View broadcast events

## Database Schema

### Workouts Table
- `id` - Primary key
- `user_id` - Foreign key to users
- `name` - Workout name
- `date` - Workout date (datetime)
- `timestamps`

### Exercises Table
- `id` - Primary key
- `name` - Exercise name
- Additional exercise metadata
- `timestamps`

### Exercise_Workout Pivot Table
- `exercise_id` - Foreign key to exercises
- `workout_id` - Foreign key to workouts
- `sets` - Number of sets performed
- `repetitions` - Number of repetitions per set
- `weight` - Weight used
- `unit` - Unit of measurement (kg/lbs)
- `timestamps`

## Technology Stack

- **Framework**: Laravel (PHP)
- **Frontend**: Laravel Blade templates with JavaScript
- **Real-time**: Laravel Broadcasting & Echo
- **Authentication**: Laravel's built-in authentication
- **Authorization**: Laravel Policies
- **Database**: MySQL/PostgreSQL (configurable)

## Setup Instructions

### Prerequisites
- PHP 8.1 or higher
- Composer
- Node.js & NPM
- MySQL or PostgreSQL database

### Installation

1. **Install PHP dependencies**
   ```bash
   cd "gymApp copy v0"
   composer install
   ```

2. **Install JavaScript dependencies**
   ```bash
   npm install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Configure database in `.env`**
   ```
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=gymapp
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

5. **Run migrations**
   ```bash
   php artisan migrate
   ```

6. **Build assets**
   ```bash
   npm run dev
   ```

7. **Start development server**
   ```bash
   php artisan serve
   ```

8. **For broadcasting (optional)**
   Configure your broadcasting driver in `.env` and run:
   ```bash
   php artisan queue:work
   ```

## Usage

### Creating a Workout
1. Register/Login to the application
2. Navigate to `/workouts/create`
3. Enter workout name and date
4. Add exercises with sets, reps, weight, and units
5. Submit to save

### Managing Exercises
1. Visit `/exercises` to view your exercise library
2. Create new exercises with `/exercises/create`
3. Edit or delete existing exercises (only your own)

### Duplicating Workouts
- Use the duplicate feature to quickly create a new workout based on an existing one
- Useful for recurring workout routines

## Security Notes

- All workout and exercise routes are protected by authentication middleware
- Users can only view, edit, and delete their own content
- Policies enforce authorization at the controller level
- Some policy checks are commented out in routes (lines 24, 27) - ensure these are enabled in production

## Future Enhancements

Potential features to add:
- Progress tracking and analytics
- Workout templates and programs
- Social features (share workouts, follow friends)
- Mobile app integration
- Exercise instructions and videos
- Personal records (PRs) tracking
- Calendar view of workouts

## License

This project is open-source software.

## Contributing

Contributions are welcome! Please ensure all tests pass and follow Laravel coding standards.
