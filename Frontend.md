## Frontend Overview

- **Frameworks:** Next.js, TypeScript
- **UI Template:** [assistant-ui](https://www.assistant-ui.com/)
- **Custom LLM Streaming:**  
  The frontend uses a `CustomRuntimeProvider.tsx` component to connect with a backend LLM API. This provider streams chatbot responses in real-time to the home page, enabling interactive conversations.  
  - Integrates with `@assistant-ui/react` for chat UI and runtime management.
  - Handles message formatting, streaming, and error handling for robust user experience.
