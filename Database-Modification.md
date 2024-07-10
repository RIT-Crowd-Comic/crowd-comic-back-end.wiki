## Initial Setup 
1. Follow [Prisma's Data Guide](https://www.prisma.io/dataguide/postgresql/setting-up-a-local-postgresql-database) to install Postgres on your machine
    - Be sure to make your password something easy to type, such as `qwe` since you will be typing it a lot.
    - **Windows users**  have the option of running `psql` through the command prompt. This is for those who tire of reopening `SQL Shell` every time they need to restart the database. 
        1. Put the following paths inside your system PATH environment variables: 
            - `C:\Program Files\PostgreSQL\[postgres version]\bin`
            - `C:\Program Files\PostgreSQL\[postgres version]\lib`
        2. Run the command prompt and type `psql`, you should be prompted to put your password in.
2. If you're having issues importing `sequelize`, `@sequelize/core`, `..`, or `sequelize-typescript` after running `npm i`:
   - close and reopen your IDE
   - restart your PC

## Set Up Local Database

### .env file
Set up your `.env` file

```
DATABASE_URL=postgres://[user]:[password]@localhost:[port]/[database]
```

- user - your postgres username
- password - your postgress password
- port - the port number (probably 5432)
- database - the name of the database that you set up (see next steps to get the name)


### Run Local Database

- To run in `psql` (this needs to be done at least once to run the DB in VS code) :
    1. open the `psql` tool and just hit enter to default everything (optionally create username/password or enter the name of an existing database)
    2. `\list`
    3. `CREATE DATABASE lower_case_name;`
    4. `\list` - review the new database you just created
    5. `\c your_new_database` - connect to the database
    5. Test out any SQL queries you want with the new database
    `\?` or `\help` to check out additional commands

    - Note: ALL SQL COMMANDS END IN A `;` (this also means you can spread queries over several lines, as long as the last one has a semicolon)
    
- To run the DB via VSCode, run `npm run start-watch` in the terminal. You should see `Listening to port [number]` logged in the terminal

## S3 Setup
Here is a video running through an s3 setup: [Tutorial](https://www.youtube.com/watch?v=eQAIojcArRY&start=1749)

Also add  to the bucket policy
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowUserAccess",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::767397861890:user/application name"
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::bucket-name",
                "arn:aws:s3:::bucket-name/*"
            ]
        }
    ]
}
```

## Testing Queries

Queries should be tested on a local database (i.e. set .env `DATABASE_URL=postgres://user:pass@localhost:5432/example_database`). 

### Testing through Postman
[Postman](https://www.postman.com/) can be integrated into visual studio, or used externally. Create an account, and connect the router for the specific query to test. Ensure the server is online locally before testing. 

### Check that it worked.
To Ensure data is actually modified correctly, open an instance of `psql` and look through the tables in your local test database. Example commands
```
\c test_database     -- optional if you're already connected
\dt                  -- list all tables
select * from users; -- ';' is required to run a SQL query
```