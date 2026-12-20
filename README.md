# Sharp Systems and Services: site + AI chat assistant

public/index.html            the website (chat widget included)
netlify/functions/chat.js    serverless function that calls Gemini (keeps the API key private)
netlify.toml                 tells Netlify where the site and function live

## Deploy (existing site, using the Netlify CLI)

1. Get a free API key: https://aistudio.google.com/api-keys
2. In this folder run:
     npx netlify-cli login
     npx netlify-cli link          (pick sharp-systems-and-services)
     npx netlify-cli env:set GEMINI_API_KEY "your-key-here"
     npx netlify-cli env:set GEMINI_MODEL "gemini-3.8-flash"
     npx netlify-cli deploy --prod
   (Or set the two variables in Netlify: Site configuration > Environment variables, then deploy.)
3. Open the site, click "Ask about Rutvik" and test.

## Editing what the bot knows
Edit SYSTEM_PROMPT in netlify/functions/chat.js, then deploy again.
Keep client names out of it, same as on the site.

## If the bot says "I can't answer right now"
Check Netlify > Logs > Functions. Usual causes: missing GEMINI_API_KEY, or a model name
that Google has retired (copy a current free-tier model ID from AI Studio into GEMINI_MODEL).
