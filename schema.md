# Database Schema

## `orders`
| column name       | data type | details               |
|:------------------|:---------:|:----------------------|
| `id`              | integer   | not null, primary key |
| `name`            | string    | not null              |
| `email`           | string    | not null              |
| `phone`           | string    | not null              |
| `pickup_time`     | string    | not null, default: asap |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

## `items`
| column name       | data type | details               |
|:------------------|:---------:|:----------------------|
| `id`              | integer   | not null, primary key |
| `quantity`        | integer   | not null, default: 1  |
| `name`            | string    | not null              |
| `department`      | string    | not null, in list of depts |
| `brand`           | string    | not null              |
| `size`           | string    | not null              |
| `substitutions`   | boolean   | default: true        |
| `notes`           | text      |                        |
| `order_id`        | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

+ `order_id` references `orders`
+ index on `order_id