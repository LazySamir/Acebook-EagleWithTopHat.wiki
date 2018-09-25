#### *WE DO NOT UPDATE SCHEMA* 
we update migrations, which updates the schema. When you run db:migrate, this iterates over each migration file, and updates the schema inline with the most recent one.

`$ rails generate migration create_post` creates a 'posts' table.

`$ rails generate migration create_post user:references` creates a 'posts' table with a user foreign key. This can be seen in the schema file as it will append add_foreign_key "posts", "users" to the bottom.

`$ rake db:drop db:create db:migrate` is one command to drop old table, create new table, and use migrations to update schema.

- The create keyword in the rails migration command informs rails that the migration should create a table. This also enables the use of ':references' to create foreign keys.

Learning Process:
- Initially attempt to create tables by updating schema.rb then running db:create and db:migrate.
This reverted schema.rb to original state. Realised we need to adjust tables first so ran Rails generate migration users.
- This created a timestamped migration file within the db/migration folder. This where we create our table generation instructions.
