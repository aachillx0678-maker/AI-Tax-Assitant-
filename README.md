# AI Tax Assistant

This project is an MVP for an AI Tax Assistant using OpenAI as the LLM provider and Telegram for notifications.

## One-Click Deploy Instructions

### Backend (Render)
1. Connect your Render account.
2. Deploy the backend with the following YAML configuration:
   ```yaml
   services:
     - type: web
       name: ai-tax-assistant-backend
       env: python
       buildCommand: pip install -r requirements.txt
       startCommand: python app.py
   ```

### Frontend (Vercel)
1. Connect your Vercel account.
2. Deploy the frontend with the following configuration:
   ```json
   {
     "version": 2,
     "builds": [
       {
         "src": "index.js",
         "use": "@vercel/static"
       }
     ]
   }
   ```

### Database (Supabase)
1. Connect your Supabase account.
2. Set up the database using the provided configurations.

## Environment Variables
Create a `.env` file based on the `env.example` to set up your environment variables.

## License
This project is licensed under the MIT License.

## Contributing
Please read the [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.
