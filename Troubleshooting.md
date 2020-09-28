## Prerequisites
- PostgreSQL

You can run your instance locally which, when installing, defaults to the connection string listed in [`.env.example`](https://github.com/ysolomon/sample-backend/blob/master/.env.example). Or you can connect to a cloud service such as Heroku and manage your live PostgreSQL instance remotely. You will need to construct your connection string in the latter case using the details available on your respective cloud service.

## Startup

Some things to note if running into issues with the start script first time through...
- Dotenv requires a path system variable (`DOTENV_CONFIG_PATH`) to safely load the connection secrets in the `.env` file. It does this by forcing the user to make their own secrets and mask the file via `.gitignore`. If you ignore this step the app will deploy without a connection to your Postgres database.