# CF AI Agent

A Cloudflare-powered AI agent project built with the Agents starter template. This project demonstrates how to create intelligent chat agents using Cloudflare Workers and modern AI capabilities.

## Project Structure

```
cf_ai_agent/
├── agents-starter/         # Main application directory
│   ├── src/               # Source code
│   │   ├── app.tsx        # Chat UI implementation
│   │   ├── server.ts      # Chat agent logic
│   │   ├── tools.ts       # Tool definitions
│   │   ├── utils.ts       # Helper functions
│   │   └── styles.css     # UI styling
│   ├── tests/             # Test files
│   ├── package.json       # Dependencies and scripts
│   ├── wrangler.jsonc     # Cloudflare Workers configuration
│   └── README.md          # Detailed project documentation
└── README.md              # This file
```

## Features

- 💬 Interactive chat interface with AI
- 🛠️ Built-in tool system with human-in-the-loop confirmation
- 📅 Advanced task scheduling (one-time, delayed, and recurring via cron)
- 🌓 Dark/Light theme support
- ⚡️ Real-time streaming responses
- 🔄 State management and chat history
- 🎨 Modern, responsive UI

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later)
- [Cloudflare account](https://dash.cloudflare.com/sign-up)
- [OpenAI API key](https://platform.openai.com/api-keys)

## Quick Start

1. **Clone and navigate to the project:**
   ```bash
   cd agents-starter
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   ```bash
   cp dev.vars.example .dev.vars
   ```

   Edit `.dev.vars` and add your OpenAI API key:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

4. **Start the development server:**
   ```bash
   npm start
   ```

5. **Deploy to Cloudflare:**
   ```bash
   npm run deploy
   ```

## Available Scripts

In the `agents-starter` directory, you can run:

- `npm start` - Start the development server
- `npm run deploy` - Build and deploy to Cloudflare Workers
- `npm test` - Run the test suite
- `npm run types` - Generate TypeScript types for Cloudflare Workers
- `npm run format` - Format code using Prettier
- `npm run check` - Run type checking and linting

## Development

For detailed development instructions, customization guides, and examples, see the [agents-starter README](./agents-starter/README.md).

## Tech Stack

- **Runtime:** Cloudflare Workers
- **Framework:** React + TypeScript
- **AI SDK:** Vercel AI SDK with OpenAI
- **Styling:** Tailwind CSS
- **Build Tool:** Vite
- **Package Manager:** npm

## Learn More

- [Cloudflare Agents Documentation](https://developers.cloudflare.com/agents/)
- [Cloudflare Workers Documentation](https://developers.cloudflare.com/workers/)
- [Agents npm package](https://www.npmjs.com/package/agents)

## License

MIT