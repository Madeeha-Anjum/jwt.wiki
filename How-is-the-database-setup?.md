## How the database works for the todo app

1. Schema -> one to many relationship aka single user to many todos
  
  ```sql
      <!-- USERS TABLE -->
  -- +-----------------+---------+
  -- | Column Name | Type        |
  -- +-----------------+---------+
  -- | id[PRIMARY KEY] | int     |
  -- | email           | varchar |
  -- | username        | varchar |
  -- | first_name      | varchar |
  -- | last_name       | varchar |
  -- | hashed_password | varchar |
  -- | is_active       | varchar |
  -- +-----------------+---------+

      <!-- TODO TABLE -->
      <!-- This table holds the foreign key to the user table -->
  -- +---------------------+---------+
  -- | Column Name | Type            |
  -- +---------------------+---------+
  -- | id[PRIMARY KEY]     | int     |
  -- | title               | varchar |
  -- | description         | varchar |
  -- | priority            | int     |
  -- | complete            | bool    |
  -- | Owner[FOREIGN KEY]  | int     |
  -- +---------------------+---------+

   ```
