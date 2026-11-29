1. Get an IQAir API key here: https://dashboard.iqair.com/personal/api-keys
2. Get an OpenWeather API key here: https://home.openweathermap.org/api_keys (the server uses it for city search and air-pollution history)
3. Copy `.env.example` to `.env` and paste both keys:
   ```bash
   cp .env.example .env
   ```
4. Install and start (Node 22.21+; the start script loads `.env` with Node's built-in `--env-file`):
   ```bash
   npm install
   npm start
   ```
   Then open http://localhost:3001
5. Claude first chat with prototype: https://claude.ai/share/75b60142-0a39-4cf8-a487-f3ddd329d2c3
