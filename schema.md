# Database Schema
Note: All tables contain an 'id' column as their primary key.
## Users
| Column | Datatype | Details |
| --- | --- | --- |
| username | string | not null |
| email | string | not null |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| profile_img | attachment | |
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
| recipe_video_url | string | |
| recipe_img | attachment | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

Title is indexed to support searching by keyword.
```
belongs_to :author,
  class_name: :User,
  foreign_key: :author_id,
  primary_key: :id

has_many :comments, dependent: :destroy
has_many :steps, dependent: :destroy

(bonus) 
has_many :categories
has_many :videos, dependent: :destroy
has_many :images, dependent: :destroy
has_many :favorites, dependent: :destroy
```

## Steps
| Column | Datatype | Details |
| --- | --- | --- |
| title | string | not null |
| body | string | not null |
| order | integer | not null, indexed |
| recipe_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |
```
belongs_to :recipe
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

# Bonus Tables (if time permits)
Note: Videos and images will be split out to their own tables as a bonus.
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
## categories_recipes (joins table)
| Column | Datatype | Details |
| --- | --- | --- |
| category_id | integer | not null |
| recipe_id | integer | not null |
```
belongs_to :category
belongs_to :recipe
```
## Categories
| Column | Datatype | Details |
| --- | --- | --- |
| name | string | not null, indexed |
```
has_many :categories_recipes
has_many :recipes,
  through: :categories_recipes,
  source: :recipe
```
## Favorites (Join Table)
| Column | Datatype | Details |
| --- | --- | --- |
| user_id | integer | unique pair, not null |
| recipe_id | integer | unique pair, not null |
```
belongs_to :user
belongs_to :recipe
```