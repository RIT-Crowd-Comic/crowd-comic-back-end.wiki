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
## Creating a Model
All models are contained in [src/database/models/](/RIT-Crowd-Comic/app-data/tree/main/src/database/models/).
All models should have the following exports
- `define()` - a function to initialize the model
- `IModel` [optional] - a reference to the model interface 

After creating a model, it is recommended to add the exports to [src/database/models/index.ts](/RIT-Crowd-Comic/app-data/tree/main/src/database/models/index.ts).

Models can be created in one of two ways: using [`Model.init`](https://sequelize.org/docs/v6/other-topics/typescript/#the-case-of-modelinit) or [`Sequelize.define`](https://sequelize.org/docs/v6/other-topics/typescript/#usage-of-sequelizedefine). For example, the `User` model is created using `Sequelize.define`. 

```ts
// src/database/models/user.model.ts
interface IUser extends Model<InferAttributes<IUser>, InferCreationAttributes<IUser>> {
    id: CreationOptional<string>,
    username: string,
    display_name: string,
    email: string,
    password: string,
}

const define = (sequelize: Sequelize): void => {
    sequelize.define<IUser>(
        'user',
        {
            // id: {} is required
            username: {
                type: DataTypes.STRING,
                allowNull: false,
                unique: true,
                validate: {
                    // username can contain any of the following characters, with length 8-20
                    is: /^[a-zA-Z0-9!@#$%^&*()\-=_+\[\]\{\}]{8,20}$/
                }
            },
            // ... additional properties
        }
    );
}

export { define, type IUser }

```

## Creating Associations (foreign keys)
When using sequelize, [associations](https://sequelize.org/docs/v6/core-concepts/assocs/) are a necessity for creating foreign keys. Associations are created in [src/database/initializeModels.ts#setupAssociations](/RIT-Crowd-Comic/app-data/tree/main/src/database/initializeModels.ts) using one of the following Model instance methods: `hasOne()`, `hasMany()`, `belongsTo()`, `belongsToMany()`. A foreign key can be specified in any of the `has` methods. Any time a `has` method is called on a parent model, a complementary `belongsTo` must be called on the child model in order to correctly set up a relationship. 

```js
const setupAssociations = (sequelize : Sequelize) => {

    //grab the models
    const { user, panel_set } = sequelize.models;

    // 'foreignKey' refers to the foreign key inside of 'panel_set' and by default binds to the primary key of 'user'
    // 'sourceKey' is unnecessary here, but could be used when binding to an attribute other than the primary key.
    user.hasOne(panel_set, { foreignKey: 'author_id', sourceKey: 'id' });
    panel_set.belongsTo(user);

    //set up the relationships
};
```

## Creating Queries
All database queries are implemented with [sequelize](https://sequelize.org/) as opposed to raw SQL. Sequelize allows us to easily implement database tables in JS/TS and ensures data is handled securely. All queries are implemented as a function in [src/database/services/](/RIT-Crowd-Comic/app-data/tree/main/src/database/services/), in a file labeled `ModelService.ts`. Here is an example of how `UserService.ts` is implemented.
```ts
/**
 * Information required to create a new user
 */
interface UserConfig {
    password: string,
    email: string,
    display_name: string,
}

interface UserInfo {
    email: string,
    display_name: string,
    id: string,
}


const PASSWORD_SALT_ROUNDS = 10;

/**
 * Create a new user
 * @param {} newUser 
 */
const createUser = (sequelize : Sequelize) => async (newUser: UserConfig): Promise<UserInfo> => {

    const { display_name, email, id } = await sequelize.models.user.create({
        email:        newUser.email,
        password:     await bcrypt.hash(newUser.password, PASSWORD_SALT_ROUNDS),
        display_name: newUser.display_name,
    }) as IUser;

    return { display_name, email, id };
};

export {
    createUser, other functions here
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