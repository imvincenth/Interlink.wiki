### **`Users`**
|       Column      | Data Type |             Details            |
|:-----------------:|:---------:|:------------------------------:|
| `id`              |  integer  | not null, **primary key**      |
| `email`           |   string  | not null, indexed, unique      |
| `password_digest` |   string  | not null                       |
| `session_token`   |   string  | not null, indexed, unique      |
| `profile_id`      |  integer  | not null, indexed, foreign key |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

- `profile_id` references `profiles`
- index on `email, unique: true`
- index on `session_token, unique: true`
- index on `profile_id, `

<br/>

### **`Posts`**
|    Column    | Data Type |             Details            |
|:------------:|:---------:|:------------------------------:|
| `id`         |  integer  | not null, **primary key**      |
| `body`       |    text   | not null                       |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

- `user_id` references `users`
- index on `user_id`

<br/>

### **`Comments`**
|    Column    | Data Type |             Details            |
|:------------:|:---------:|:------------------------------:|
| `id`         |  integer  | not null, **primary key**      |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `comment_id` |  integer  | optional, indexed, foreign key |
| `post_id`    |  integer  | optional, indexed, foreign key |
| `body`       |  string   | not null                       |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

- `user_id` references `users`
- `comment_id` references `comments`
- `post_id` references `posts`
- index on `user_id, unique: true`
- index on `comment_id`
- index on `post_id`

<br/>

### **`Reactions`**
|     Column     | Data Type |             Details            |
|:--------------:|:---------:|:------------------------------:|
| `id`           |  integer  | not null, **primary key**      |
| `reactor_id`   |  integer  | not null, indexed, foreign key |
| `comment_id`   |  integer  | optional, indexed, foreign key |
| `post_id`      |  integer  | optional, indexed, foreign key |
| `react_type`   |   string  | not null                       |
| `created_at`   |  datetime | not null                       |
| `updated_at`   |  datetime | not null                       |

(Joins)

- `reactor_id` references `users`
- `comment_id` references `comments`
- `post_id` references `posts`
- index on `reactor_id`
- index on `comment_id`
- index on `post_id`

<br/>

### **`Connections`**
|     Column     | Data Type |             Details            |
|:--------------:|:---------:|:------------------------------:|
| `id`           |  integer  | not null, **primary key**      |
| `connector_id` |  integer  | not null, indexed, foreign key |
| `connectee_id` |  integer  | not null, indexed, foreign key |
| `status`       |  boolean  | not null                       |
| `created_at`   |  datetime | not null                       |
| `updated_at`   |  datetime | not null                       |

- `connector_id` references `users`
- `connectee_id` references `users`
- index on `connector_id`
- index on `connectee_id`

<br/>

### **`Education`**
|       Column       | Data Type |             Details            |
|:------------------:|:---------:|:------------------------------:|
| `id`               |  integer  | not null, **primary key**      |
| `profile_id`       |  integer  | not null, indexed, foreign key |
| `school`           |   string  | not null                       |
| `degree`           |   string  | optional                       |
| `subject`          |   string  | optional                       |
| `start_date`       |  integer  | optional                       |
| `end_date`         |  integer  | optional                       |
| `grade`            |   string  | optional                       |
| `extracurriculars` |    text   | optional                       |
| `description`      |    text   | optional                       |
| `created_at`       |  datetime | not null                       |
| `updated_at`       |  datetime | not null                       |

- `profile_id` references `profiles`
- index on `profile_id`

<br/>

### **`Experience`**
|       Column      | Data Type |             Details            |
|:-----------------:|:---------:|:------------------------------:|
| `id`              |  integer  | not null, **primary key**      |
| `profile_id`      |  integer  | not null, indexed, foreign key |
| `title`           |   string  | not null                       |
| `employment_type` |   string  | optional                       |
| `company`         |   string  | not null                       |
| `location`        |   string  | optional                       |
| `start_date`      |  integer  | not null                       |
| `current_role`    |  boolean  | not null                       |
| `end_date`        |  integer  | not null                       |
| `industry`        |   string  | not null                       |
| `headline`        |    text   | not null                       |
| `description`     |    text   | optional                       |
| `created_at`      |  datetime | not null                       |
| `updated_at`      |  datetime | not null                       |

- `profile_id` references `profiles`
- index on `profile_id`

<br/>

### **`Profiles`**
|      Column     | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
| `id`            |  integer  | not null, **primary key** |
| `user_id`       |  integer  | indexed, foreign key      |
| `education_id`  |  integer  | indexed, foreign key      |
| `experience_id` |  integer  | indexed, foreign key      |
| `first_name`    |   string  | not null                  |
| `last_name`     |   string  | not null                  |
| `pronouns`      |   string  | optional                  |
| `headline`      |    text   | not null                  |
| `description`   |    text   | optional                  |
| `created_at`    |  datetime | not null                  |
| `updated_at`    |  datetime | not null                  |

(Joins)

- `user_id` references `user`
- `education_id` references `education`
- `experience_id` references `experience`
- index on `user_id`
- index on `education_id`
- index on `experience_id`

<br/>