# Database Schema and Rails Associations

## `artists`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `name`                  | string    | not null, indexed, unique                   |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :artists, :name`
+ `Artist` associations
  + `has_many :album_credits, foreign_key: :album_artist_id, class_name: :AlbumCredit`
  + `has_many :albums, through: :album_credits`
  + `has_many :feature_credits, foreign_key: :featured_artist_id, class_name: :FeatureCredit`
  + `has_many :featured_in_songs, through: :feature_credits`
  + `has_many :production_credits, foreign_key: :producing_artist_id, class_name: :ProductionCredit`
  + `has_many :produced_songs, through: :production_credits`
+ Notes
  + add an association for "has_many songs" --> will need to go through albums
  
## `albums`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `title`                 | string    | not null, indexed                           |
| `release_date`          | date      | optional                                    |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :albums, :title`
+ `Album` associations
  + `has_many :artist_credits, foreign_key: :album_id, class_name: :AlbumCredit`
  + `has_many :album_artists, through :artist_credits`
  + `has_many :songs_on_album, foreign_key: :album_id, class_name: :Song`
  + `has_many :album_comments, as: :commentable, class_name: :Comment`
  + `has_many :album_annotations, as: :annotatable, class_name: :Annotation`
+ Notes
  
## `songs`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `album_id`              | integer   | not null, indexed, foreign key              |
| `track_name`            | string    | not null, indexed                           |
| `track_number`          | integer   | optional                                    |
| `sampled_song_artist_id`| integer   | indexed, foreign key, optional              |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :songs, :album_id`
  + `add_index :songs, :track_name`
+ `Song` associations
  + `belongs_to :album, foreign_key: :album_id, class_name: :Album`
  + `has_many :verses, foreign_key: :song_id, class_name: :Verse`
  + `has_many :featured_artist_credits, foreign_key: :featured_in_song_id, class_name: :FeatureCredit`
  + `has_many :featured_artists, through: :featured_artist_credits`
  + `has_many :producing_artist_credits, foreign_key: :produced_song_id, class_name: :ProductionCredit`
  + `has_many :producing_artists, through: :producing_artist_credits`
  + `has_many :samples_a_song_credits, foreign_key: :song_that_samples_id, class_name: :Song`
  + `has_many :songs_it_samples, through: :samples_a_song_credits`
  + `has_many :is_sampled_by_a_song_credits, foreign_key: :song_being_sampled_id, class_name: :Song`
  + `has_many :songs_that_sample_it, through: :is_sampled_by_a_song_credits`
  + `has_many :song_annotations, as: :annotatable, class_name: :Annotation`
  + `has_many :song_comments, as: :commentable, class_name: :Comment`
  + add an association for "has_many artists" --> will need to go through albums
+ Notes

## `verses`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `song_id`               | integer   | not null, indexed, foreign key              |
| `verse_number`          | integer   | not null                                    |
| `body`                  | string    | not null                                    |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :verses, :song_id`
+ `Verse` associations
  + `belongs_to :song, foreign_key: :song_id, class_name: :Song`
  + `has_many :verse_annotations, as: :annotatable, class_name: :Annotation`
+ Notes

## `album_credits`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `album_artist_id`       | integer   | not null, indexed, foreign key              |
| `album_id`              | integer   | not null, indexed, foreign key              |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :album_credits, :album_id`
  + `add_index :album_credits, :album_artist_id`
+ `AlbumCredit` associations
  + `belongs_to :album_artist, foreign_key: :album_artist_id, class_name: :Artist`
  + `belongs_to :album, foreign_key: album_id, class_name: :Album`
+ Notes
  
## `feature_credits`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `featured_artist_id`    | integer   | not null, indexed, foreign key              |
| `featured_in_song_id`   | integer   | not null, indexed, foreign key              |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :feature_credits, :featured_in_song_id`
  + `add_index :feature_credits, :featured_artist_id`
+ `FeatureCredit` associations
  + `belongs_to :featured_artist, foreign_key: :featured_artist_id, class_name: :Artist`
  + `belongs_to :featured_in_song, foreign_key: :featured_in_song_id, class_name: :Song`
+ Notes
  
## `production_credits`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `producing_artist_id`   | integer   | not null, indexed, foreign key              |
| `produced_song_id`      | integer   | not null, indexed, foreign key              |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |  

+ indexes
  + `add_index :production_credits, :produced_song_id`
  + `add_index :production_credits, :producing_artist_id`
+ `ProductionCredit` associations
  + `belongs_to :producing_artist, foreign_key: :producing_artist_id, class_name: :Artist`
  + `belongs_to :produced_song, foreign_key: :produced_song_id, class_name: :Song`
+ Notes

## `sample_credits`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `song_that_samples_id`  | integer   | not null, indexed, foreign key              |
| `song_being_sampled_id` | integer   | not null, indexed, foreign key              |
| `is_interpolation`      | boolean   | not null, default FALSE                     |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :sample_credits, :song_that_samples_id`
  + `add_index :sample_credits, :song_being_sampled_id`
+ `SampleCredit` associations
  + `belongs_to :song_that_samples, foreign_key: :song_that_samples_id, class_name: Song`
  + `belongs_to :song_being_sampled, foreign_key: :song_being_sampled_id, class_name: Song`
+ Notes

## `users`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `username`              | string    | not null, indexed, unique                   |
| `email`                 | string    | not null, indexed, unique                   |
| `password_digest`       | string    | not null                                    |
| `session_token`         | string    | not null, indexed, unique                   |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :users, :username, unique: true`
  + `add_index :users, :email, unique: true`
  + `add_index :users, :session_token, unique: true`
+ `User` associations
  + `has_many :authored_annotations, foreign_key: :annotating_user_id, class_name: :Annotation`
  + `has_many :authored_comments, foreign_key: :commenting_user_id, class_name: :Comment`
  + `has_many :authored_upvotes, foreign_key: :upvoting_user_id, class_name: :Upvote`
+ Notes
  
## `annotations`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `annotating_user_id`    | integer   | not null, indexed, foreign key              |
| `annotatable_type`      | string    | not null, indexed, polymorphic              |
| `annotatable_id`        | integer   | not null, indexed, foreign key, polymorphic |
| `is_current`            | boolean   | not null, default FALSE                     |
| `body`                  | string    | not null                                    |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :annotations, :annotating_user_id`
  + `add_index :annotations, [ :annotatable_type, :annotatable_id ]`
+ `Annotation` associations
  + `belongs_to :annotating_user, foreign_key: :annotating_user_id, class_name: :User`
  + `belongs_to :annotatable, polymorphic: :true`
    + `annotatable_type` values include `Artist`, `Album`, `Song`, `Verse`
  + `has_many :upvotes, as: :upvotable, class_name: :Upvote`
+ Notes
  
## `comments`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `commenting_user_id`    | integer   | not null, indexed, foreign key              |
| `commentable_type`      | string    | not null, indexed, polymorphic              |
| `commentable_id`        | integer   | not null, indexed, foreign key, polymorphic |
| `body`                  | string    |                                             |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :comments, :commenting_user_id`
  + `add_index :comments, [ :commentable_type, :commentable_id ]`
+ `Comment` associations
  + `belongs_to :commenting_user, foreign_key: :commenting_user_id, class_name: :User`
  + `belongs_to :commentable, polymorphic: :true`
    + `commentable_type` values include `Artist`, `Album`, `Song`
  + `has_many :upvotes, as: :upvotable, class_name: :Upvote`
+ Notes
  
## `upvotes`

| column name             | data type | details                                     |
|-------------------------|-----------|---------------------------------------------|
| `id`                    | integer   | not null, primary key                       |
| `upvoting_user_id`      | integer   | not null, indexed, foreign key              |
| `upvotable_type`        | string    | not null, indexed, polymorphic              |
| `upvotable_id`          | integer   | not null, indexed, foreign key, polymorphic |
| `is_downvote`           | boolean   | not null, default FALSE                     |
|                         |           |                                             |
| `created_at`            | datetime  | not null                                    |
| `updated_at`            | datetime  | not null                                    |

+ indexes
  + `add_index :upvotes, :upvoting_user_id`
  + `add_index :upvotes, [ :upvotable_type, :upvotable_id ]`
+ `Upvote` associations
  + `belongs_to :upvoting_user, foreign_key: :upvoting_user_id, class_name: :User`
  + `belongs_to :upvotable, polymorphic: true`
    + `upvotable_type` values include `Comment`, `Annotation`
+ Notes
