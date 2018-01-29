# Database Schema
Note: All tables contain an 'id' column as their primary key.
## Users
| Column | Datatype | Details |
| --- | --- | --- |
| username | string | not null |
| email | string | not null |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| profile_img_url | string | |
| created_at | datetime | not null |
| updated_at | datetime | not null |
```
has_many :recipes
has_many :favorites
has_many :favorite_recipes,
  through: :favorites,
  source: recipe
has_many :comments
```

## Recipes
| Column | Datatype | Details |
| --- | --- | --- |
| title | string | not null, indexed |
| body | string | not null |
| author_id | integer | not null, indexed |
| category_id | integer | (BONUS) not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

Title is indexed to support searching by keyword.
```
belongs_to :author,
  class_name: :User,
  foreign_key: :author_id,
  primary_key: :id
belongs_to :category
has_many :videos, dependent: :destroy
has_many :images, dependent: :destroy
has_many :comments, dependent: :destroy
has_many :favorites, dependent: :destroy
```
## Comments
| Column | Datatype | Details |
| --- | --- | --- |
| body | string | not null |
| author_id | integer | not null, indexed |
| recipe_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
```
belongs_to :author,
  class_name: :User,
  foreign_key: :author_id,
  primary_key: :id
belongs_to :recipe
```

## Videos
| Column | Datatype | Details |
| --- | --- | --- |
| video_url | string | not null |
| recipe_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
```
belongs_to :recipe
```
## Images
| Column | Datatype | Details |
| --- | --- | --- |
| img_url | string | not null |
| recipe_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
```
belongs_to :recipe
```
# Bonus Tables (if time permits)
## Categories
| Column | Datatype | Details |
| --- | --- | --- |
| name | string | not null, indexed |
```
has_many :recipes
```
## Favorites (Join Table)
| Column | Datatype | Details |
| --- | --- | --- |
| user_id | integer | unique pair, not null |
| recipe_id | integer | unique pair, not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
```
belongs_to :user
belongs_to :recipe
```