# Building Home-Cooked Apps with AI Tools

Welcome to the course materials for "Building Home-Cooked Apps with AI Tools"! This repository contains examples, tutorials, and resources to help you build web applications using AI assistance.

## Course Overview

This course teaches you how to leverage AI tools (particularly Claude and Cursor) to build web applications efficiently. The focus is on creating personal tools and solutions rather than commercial applications.

### What You'll Learn

- How to use AI tools effectively for development
- Building web apps with HTML, JavaScript, and APIs
- Best practices for AI-assisted development
- Secure API integration techniques
- Local-first application development

## Prerequisites

- A computer with a modern web browser
- Free accounts for:
  - [Cursor IDE](https://cursor.com/)
  - [Claude](https://claude.ai/)
  - (Optional) GitHub account
- (Optional, for the API apps in `apps/ai-scheduler/` and `apps/geo-spatial-app-air-quality/`) [Node.js](https://nodejs.org/) 22.21 or newer: their start scripts load `.env` with Node's built-in `--env-file`

## Repository Structure

- `presentation/` - the course slides (`presentation.html`, built from `presentation.md`)
- `apps/` - example apps built during the course, from single-file HTML pages to Node apps with an API backend
- `demos/` - live-session demos in presentation order (see [demos/README.md](demos/README.md))
- `tutorials/` - step-by-step guides for Claude, Cursor, rules and secure API integration
- `assets/` - diagrams and images used in the slides

## Code and Resources for O'Reilly Course: 'Building Home-Cooked Apps with AI Tools'

- Course URL: https://www.oreilly.com/live-events/building-home-cooked-apps-with-ai-tools/0642572013427/
- Github url: https://github.com/EnkrateiaLucca/building-apps-with-ai-tools

## Quick Start

1. Clone this repository:
```bash
git clone https://github.com/EnkrateiaLucca/building-apps-with-ai-tools.git
cd building-apps-with-ai-tools
```

2. Explore the example apps in the `apps/` directory
3. Follow the tutorials in the `tutorials/` directory
4. Open the slides: `presentation/presentation.html`

Run the HTML apps from a local server (the Live Server extension in Cursor), not by double-clicking: on `file://` loading local JSON fails and `localStorage` is unreliable. The Node apps need Node.js 22.21+: in the app folder, copy `.env.example` to `.env`, add your key, then run `npm install` and `npm start`.

## Example Applications

### 1. Quiz Application
A simple quiz app demonstrating:
- Basic HTML/JS structure
- Separation of data and logic
- Mobile-responsive design

### 2. Geo-Spatial Air Quality App
A more complex application showing:
- API integration
- Environment variable handling
- Backend proxy setup
- Interactive mapping
- Real-time data visualization

## Development Workflow

1. **Planning Phase**
   - Problem definition with Claude
   - Research using AI tools
   - Flow diagramming (using Claude's mermaid capabilities)

2. **Specification**
   - Writing detailed spec docs
   - Setting up project rules (`AGENTS.md` or `.cursor/rules/`)
   - Defining project structure

3. **Development**
   - Prototyping with Claude Artifacts/Projects
   - Implementation with Cursor
   - Testing and refinement

4. **Best Practices**
   - Security considerations
   - Code organization
   - API handling
   - Error management

## AI Tools Guide

### Claude
- Multi-modal chat capabilities
- 1M-token context
- Code generation and review
- Project management features
- [Claude Tokenizer Tool](https://claude-tokenizer.vercel.app/)

### Cursor IDE
- AI-enhanced code editor
- Spec document support
- Project rules: `AGENTS.md` and `.cursor/rules/`
- File referencing with @ symbol
- [Cursor Documentation](https://cursor.com/docs)

## Tutorials

1. [Building Your First Web App](tutorials/first-web-app.md)
2. [Local-First Development](tutorials/local-first-dev.md)
3. [Claude AI Walkthrough](tutorials/claude-walkthrough.md) - Learn AI-powered development with Claude
4. [Cursor IDE Guide](tutorials/cursor-walkthrough.md) - Master the AI-enhanced code editor
5. [Cursor Rules Tutorial](tutorials/cursor-rules-tutorial.md) - Advanced AI consistency with custom rules
6. [Secure API Integration](tutorials/secure-api-integration.md) - Build secure web apps with API integration

## Best Practices

### Security
- Never expose API keys in frontend code
- Use environment variables
- Implement backend proxies
- Follow HTTPS best practices

### Code Organization
- Separate data from logic
- Use consistent naming conventions
- Follow accessibility guidelines
- Implement proper error handling

### Development Process
- Start with clear specifications
- Use project rules (`AGENTS.md` or `.cursor/rules/`) for consistency
- Implement iterative development
- Test thoroughly

## Additional Resources

- [Cursor Rules Examples](https://github.com/PatrickJS/awesome-cursorrules)
- [Claude Documentation](https://platform.claude.com/docs)
- [Web Security Best Practices](https://owasp.org/www-project-top-ten/)

## Contributing

Feel free to submit issues and enhancement requests!

## Contact

- Instructor: Lucas Soares
- LinkedIn: [Lucas Soares](https://www.linkedin.com/in/lucas-soares-969044167/)
- Twitter: [@LucasEnkrateia](https://x.com/LucasEnkrateia)
- YouTube: [Automata Learning Lab](https://www.youtube.com/@automatalearninglab)
- Email: lucasenkrateia@gmail.com

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.