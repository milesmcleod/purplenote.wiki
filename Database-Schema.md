# Database Schema

## `users`

| column name         | data type  | details                        |
| ------------------- | ---------- | ------------------------------ |
| `id`                | integer    | not null, primary key          |
| `email`             | string     | not null, indexed, unique      |
| `username`          | string     | not null, indexed, unique      |
| `img_url`           | string     | not null                       |
| `password_digest`   | string     | not null                       |
| `session_token`     | string     | not null, indexed, unique      |
| `created_at`        | datetime   | not null                       |  
| `updated_at`        | datetime   | not null                       |  

## `notes`

| column name         | data type  | details                        |
| ------------------- | ---------- | ------------------------------ |
| `id`                | integer    | not null, primary key          |
| `title`             | string     | not null                       |
| `contents`          | string     | not null                       |
| `owner_id`          | integer    | not null, indexed, foreign key |
| `notebook_id`       | integer    | not null, indexed, foreign key |
| `shortcut_id`       | integer    | foreign key                    |
| `trash_boolean`     | boolean    | not null                       |
| `created_at`        | datetime   | not null                       |
| `updated_at`        | datetime   | not null                       |

## `notebooks`

| column name         | data type  | details                        |
| ------------------- | ---------- | ------------------------------ |
| `id`                | integer    | not null, primary key          |
| `title`             | string     | not null                       |
| `owner_id`          | integer    | not null, indexed, foreign key |
| `shortcut_id`       | integer    | foreign key                    |
| `created_at`        | datetime   | not null                       |
| `updated_at`        | datetime   | not null                       |

## `taggings` (joins table)

| column name         | data type  | details                        |
| ------------------- | ---------- | ------------------------------ |
| `id`                | integer    | not null, primary key          |
| `tag_id`            | integer    | not null, indexed, foreign key |
| `note_id`           | integer    | not null, indexed, foreign key |
| `created_at`        | datetime   | not null                       |
| `updated_at`        | datetime   | not null                       |

## `tags`

| column name         | data type  | details                        |
| ------------------- | ---------- | ------------------------------ |
| `id`                | integer    | not null, primary key          |
| `title`             | string     | not null                       |
| `owner_id`          | integer    | not null, indexed, foreign key |
| `created_at`        | datetime   | not null                       |
| `updated_at`        | datetime   | not null                       |

## `shortcuts`

| column name         | data type  | details                        |
| ------------------- | ---------- | ------------------------------ |
| `id`                | integer    | not null, primary key          |
| `owner_id`          | integer    | not null, indexed, foreign key |
| `shortcuttable_id`  | integer    | not null, indexed, foreign key |
| `shortcuttable_type`| string     | not null                       |
| `created_at`        | datetime   | not null                       |
| `updated_at`        | datetime   | not null                       |