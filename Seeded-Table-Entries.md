## Why seed table entries?

Sometimes in development, it is helpful to include sample data such as a default user, or template crowd comics. One way of doing this would be to create request handlers for populating example entries. However, this could result in smelly code, especially if you want to safely delete or modify entries. Instead, the `sequelize-cli` offers a tool for creating seeded table entries that can be safely modified.

## Setup

Generate a template seeder using the command  `npx sequelize-cli seed:create --name example-name`. This creates a seeder file following the exact same structure of a migration script (`up()` for creating the seed, `down()` for reverting the seed). 

The seed can then be run using `npx sequelize-cli db:seed --seed seed-filename` or reverted using `npm run seed:undo --seed [seed-with-datestring]` (alternatively use the `npm run seed:all ...` scripts)

## Examples
```js
// generate a template with `npx sequelize-cli seed:create --name example-name`
'use strict';

/* eslint-disable @typescript-eslint/no-var-requires */
const bcrypt = require('bcrypt');

/** @type {import('sequelize-cli').Migration} */
module.exports = {
    async up(queryInterface) {
        /**
         * Create an example user
        */
        await queryInterface.bulkInsert('users', [
            {
                id:           'aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee',
                display_name: 'example',
                email:        'example@example.com',
                password:     await bcrypt.hash('asdfASDF1234', 10),
                created_at:   '2024-07-23 09:38:33.841-07',
                updated_at:   '2024-07-23 09:38:33.841-07'

            }
        ]);
    },
    async down(queryInterface) {
        /**
         * Delete example user
         */
        await queryInterface.bulkDelete('users', { email: 'example@example.com' });
    }
};
```

## Additional Documentation
https://sequelize.org/docs/v6/other-topics/migrations/#creating-the-first-seed