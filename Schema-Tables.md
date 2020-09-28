## User
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| email         | string      | not null                  |
| username      | string      | not null, indexed         |
| last_name     | string      | not null                  |
| first_name    | string      | not null                  |
| password      | string      | not null                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |


## Project
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| owner_id      | integer     | not null                  |
| description   | string      | not null                  |
| organization  | string      | not null                  |
| location      | string      | not null                  |
| category_id   | integer     | not null                  |
| funding_goal  | integer     | not null, default(0)      |
| launch_date   | datetime    | not null                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

project belongs_to users (foreignKey owner_id)

project belongs_to category (foreignKey category_id)

## Pledge
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| project_id    | integer     | not null                  |
| backer_id     | integer     | not null                  |
| reward_id     | integer     | not null                  |
| pledge_amt    | integer     | not null                  |
| funding_goal  | integer     | not null, default(0)      |
| pledge_date   | datetime    | default(current_timestamp |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

pledge belongs_to user (foreignKey backer_id)

pledge belongs_to user (foreignKey project_id)

## Reward
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| project_id    | integer     | not null                  |
| min_donation  | integer     | not null                  |
| title         | string      | not null                  |
| picture       | string      | not null                  |
| description   | string      | not null                  |
| del_month     | string      | not null                  |
| del_year      | int         | not null                  |
| updated_at    | datetime    | not null                  |

reward belongs_to project (foreignKey project_id)


## Earned_reward
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| project_id    | integer     | not null                  |
| owner_id      | integer     | not null                  |

