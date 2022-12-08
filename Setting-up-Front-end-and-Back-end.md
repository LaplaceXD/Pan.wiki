# Setup

### Configure .envs
Before starting the two programs, create `.env` files on both the server and the client.

- Environment variables for the front-end `.env`.
```env
VITE_SERVER_URL=
```

- Environment variables for the back-end `.env`.
```env
DB_HOST=
DB_USER=
DB_DATABASE=
DB_PASSWORD=
JWT_SECRET=
JWT_ISSUER=
JWT_AUDIENCE=
JWT_ACCESS_EXP=
JWT_REFRESH_EXP=
REDIS_HOST=
REDIS_USERNAME=
REDIS_PASSWORD=
REDIS_PORT=
```

### Running the program
Run the following scripts on two separate terminals.
```bash
# Terminal 1

cd client
npm run dev
```
```bash
# Terminal 2

cd server
npm start
```