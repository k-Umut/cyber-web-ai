# CYBER AWARENESS – Vercel + Gemini

## Project files
- `index.html`: existing website UI, connected to `/api/chat`
- `api/chat.js`: Vercel serverless function that calls Gemini securely
- `vercel.json`: Vercel function configuration

## Deploy to Vercel
1. Upload this project folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Keep the project settings as the default (no build command is required).
4. In **Project Settings → Environment Variables**, add:
   - Name: `GEMINI_API_KEY`
   - Value: your Google AI Studio Gemini API key
   - Environments: Production (also Preview/Development if you need them)
5. Optionally add `GEMINI_MODEL` with value `gemini-3.8-flash`.
6. Redeploy the project after adding environment variables.

## Get the API key
Create a Gemini API key in Google AI Studio. Add it only to Vercel Environment Variables.
Do not paste the key into `index.html`, GitHub, or any public frontend code.

## Test
Open the deployed website, enter a cybersecurity question or a sample suspicious message, and send it.
The browser calls `/api/chat`; the serverless function calls Gemini.

## Notes
- This project uses Vercel Node.js Functions and the built-in `fetch` API; no npm dependencies are required.
- The chat sends the latest conversation turns to Gemini for context.
- Never submit real passwords, authentication tokens, or other secrets to the chat.
