### Prerequisites

-   [Visual Studio 2022](https://visualstudio.microsoft.com/) (with **ASP.NET and web development** workload)
-   [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
-   [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
-   [Node.js](https://nodejs.org/) (v18.18+)

### Clone the Repository

-   Open up the terminal and run the following commands:

```bash
git clone https://github.com/Learnathon-By-Geeky-Solutions/procastinators
```

### Open Solution in Visual Studio

-   Run the following commands to open directly from terminal:

```bash
cd procastinators
start FinanceTracker.sln
```

### Update Database Connection String

-   Open `appsettings.Development.json` from **FinanceTracker.Api**.
-   Update the connection string according to your database:

```json
"ConnectionStrings": {
  "DefaultConnection": // place your connection string here
}
```

### Run the API

-   Set **FinanceTracker.Api** as the startup project.
-   Press F5 to run the API (alternatively, click **▶ Start** button in the top toolbar)

### Setting Up Frontend

-   Go back to the terminal, navigate to the `frontend/finance-tracker` directory and install dependencies.

```bash
cd frontend/finance-tracker
npm i
```

### Generate Auth Secret:

-   Run the following command:

```bash
npx auth secret
```

> This will generate a `.env.local` file with `AUTH_SECRET` environment variable in it.

### Set Environment variables `.env.local`.

-   Set `AUTH_TRUST_HOST` to true
-   Set `BACKEND_BASE_URL` to the URL your API running (along with port number)

### Launch Application

-   Run the following command to run the Next.js app:

```bash
npm run dev
```

### Configure CORS (if required)

-   Next.js by default runs on `localhost:3000`. but if the default port is changed, update the CORS configuration of **FinanceTracker.Api** from `appsettings.Development.json`

```json
"Cors": {
  "AllowedOrigin": // place url here
}
```

### Fix Fetch Error (if required)

-   If you encounter fetch error due to self signed certificates, a simple work around for local development is using url with `http` in stead of `https`(if API is running on https, as https redirection is not enabled for development environment) for the `BACKEND_BASE_URL` in `env.local`
