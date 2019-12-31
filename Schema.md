# Database Schema

## `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null | 
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `biography` | string |
| `avatar` | string | 
| `city` | string |
| `country` | string |

* index on `email`, unique: true
* index on `session_token`, unique: true

## `categories`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `cat_name` | string | not null |

## `projects`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key | 
| `title` | string | not null |
| `creator_id` | integer | not null, indexed, foreign key |
| `cat_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `due_date` | datetime | not null | 
| `body` | text |
| `city` | string |
| `country` | string |

* `creator_id` references `users`
* `cat_id` references `categories`
* index on `creator_id`
* index on `cat_id`

## `pledge_levels`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `project_id` | integer | not null, indexed, foreign key |
| `amount` | integer | not null |
| `currency` | string | not null |
| `title` | string | not null |
| `description` | string | not null | 
| `estimated_delivery` | datetime | not null |
| `ship_to` | string | not null |

* `project_id` references `projects`
* index on `project_id`

## `pledges`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null |
| `backer_id` | integer | not null, indexed, foreign key |
| `pledge_level_id` | integer | not null, indexed, foreign key |
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `backer_id` references `users`
* `pledge_level_id` references `pledges`
* index on [`backer_id`, `pledge_level_id`], unique: true

## `comments`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null |
| `author_id` | integer | not null, indexed, foreign key |
| `project_id` | integer | not null, indexed, foreign key |
| `body` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
| `parent_id` | integer | 

* `author_id` references `users`
* `project_id` references `projects`
* index on `author_id`
* index on `project_id`

## `saved_projects`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `project_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `project_id` references `projects`
* index on [`user_id`, `project_id`], unique: true