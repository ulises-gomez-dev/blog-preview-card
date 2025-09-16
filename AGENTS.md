# Agent Guidelines for Blog Preview Card

## Commands
- **Start server**: `npm start` (production) or `npm run dev` (development with nodemon)
- **No linting configured** - consider adding ESLint: `npm install --save-dev eslint`
- **No testing configured** - consider adding Jest: `npm install --save-dev jest`

## Code Style

### JavaScript/Node.js
- Use CommonJS `require()` for imports (no ES modules)
- Use `const` for all variable declarations
- Add comments for server setup and routes
- Error handling: Use try-catch for async operations

### HTML
- Use semantic HTML5 elements
- Include proper meta tags and viewport
- Add descriptive alt attributes for images
- Use lowercase for all attributes and elements

### CSS
- Use CSS custom properties (variables) for colors and spacing
- Follow BEM-like naming: `.card`, `.card-tag`, `.card-title`
- Use `rem` for font sizes, `px` for borders/shadows
- Mobile-first responsive design with `@media` queries
- Group related properties: layout, then style

### General
- 2-space indentation
- Single quotes for strings
- No semicolons at end of lines
- Keep files under 100 lines when possible