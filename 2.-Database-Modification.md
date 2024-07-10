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