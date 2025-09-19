# Frontend Overview

- **Frameworks:** Next.js, TypeScript
- **UI Template:** [assistant-ui](https://www.assistant-ui.com/)
- **Custom LLM Streaming:**  
  The frontend uses a **custom LocalRuntime provider** through the `CustomRuntimeProvider.tsx` component. This enables **real-time chatbot responses** directly on the home page by connecting to the backend Python app. More information about LocalRuntime setup can be found [here](https://www.assistant-ui.com/docs/runtimes/custom/local).
- **Mermaid diagram support**