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
1. open the `psql` tool and just hit enter to default everything (optionally create username/password or enter the name of an existing database)
2. `\list`
3. `CREATE DATABASE lower_case_name;`
4. `\list` - review the new database you just created
5. `\c your_new_database` - connect to the database
5. Test out any SQL queries you want with the new database
`\?` or `\help` to check out additional commands

Note: ALL SQL COMMANDS END IN A `;` (this also means you can spread queries over several lines, as long as the last one has a semicolon)
** **

## Creating a Model
All models are contained in [src/database/models/](/RIT-Crowd-Comic/app-data/tree/main/src/database/models/).
All models should have the following exports
- `define()` - a function to initialize the model
- `Model` - a reference to the model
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

// This is the User model instance we'll be exporting
let User: ModelStatic<IUser>;

const define = (sequelize: Sequelize): void => {
    User = sequelize.define<IUser>(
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

export { User, define, type IUser }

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
All database queries are implemented with [sequelize](https://sequelize.org/) as opposed to raw SQL. Sequelize allows us to easily implement database tables in JS/TS and ensures data is handled securely. All queries are implemented as a static function in [src/database/services/](/RIT-Crowd-Comic/app-data/tree/main/src/database/services/), in a file labeled `ModelService.ts`. Here is an example of how `UserService.ts` is implemented.
```ts

/**
 * Information required to create a new user
 */
interface UserConfig {
    username: string,
    password: string,
    email: string,
    display_name: string,
}

interface AuthenticateFail {
    success: boolean,
    message?: string;
}

interface AuthenticateSuccess {
    success: boolean,
    [key: string]: any
}

/**
 * Perform queries on the 'users' table
 */
class UserService {
    /**
     * Create a new user
     * @param {} newUser 
     */
    static async createUser(newUser: UserConfig): Promise<AuthenticateSuccess | AuthenticateFail> {
        try {
            // deconstruct the response to ensure only wanted data is returned
            const { username, display_name, email } = await User.create({
                username: newUser.username,
                display_name: newUser.display_name,
                password: await hash(newUser.password, PASSWORD_SALT_ROUNDS),
                email: newUser.email,
            });
            return { username, display_name, email, success: true };
        }
        catch (err) {
            return {
                success: false,
                message: (err as Error).message
            }
        }
    }
    // ... additional static query methods
}

export default UserService
```


## Testing Queries

Queries should be tested on a local database (i.e. set .env `DATABASE_URL=postgres://user:pass@localhost:5432/example_database`). For now, test queries can be created in `database/index.ts` after the tables are synced.
```ts
syncTables(sequelize).then(
    async () => {
        console.log(await UserService.createUser(
        {
            username: 'testUser', 
            password: 'asdfASDF1$', 
            email: 'example@example.com', 
            display_name: 'James Bond'
        }));

        console.log(await UserService.authenticate('testUser', 'asdfASDF1$'))
    } );
```

To isolate and test the database queries, run the following command into the VSCode terminal
```
npx ts-node .\src\database\index.ts
```

To Ensure data is actually modified correctly, open an instance of `psql` and look through the tables in your local test database. Example commands
```
\c test_database     -- optional if you're already connected
\dt                  -- list all tables
select * from users; -- ';' is required to run a SQL query
```