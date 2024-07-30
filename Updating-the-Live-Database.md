## Through Heroku CLI (the correct way)
1. Run console

![image](https://github.com/user-attachments/assets/43276c34-1f24-4717-8987-c9ff1a1fc9b6) 

_If you do not have the Heroku CLI installed, you can use it through the Heroku browser page._

2. Run the following commands (assuming NODE_ENV and DATABASE_URL are set up in config vars)
```
npx sequelize-cli db:migrate:undo:all
npx sequelize-cli db:migrate
```

## On your local repository
1. temporary set .env `DATABASE_URL` to the live database string retrieved from Heroku config vars
2. set .env `NODE_ENV=production`
3. Run the following commands
```
npx sequelize-cli db:migrate:undo:all
npx sequelize-cli db:migrate
```
4. Revert `DATABASE_URL` to your local database connection string and `NODE_ENV=development`


# Adding seeders to the live database
Follow the exact same steps for migrations, just use the "db:seed" commands (find more commands by running `npx sequelize-cli`)