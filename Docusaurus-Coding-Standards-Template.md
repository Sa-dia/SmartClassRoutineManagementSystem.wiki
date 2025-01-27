**Author : Umma Sumaiya Jahan**

---

## Docusaurus Coding Standards Template

### 1. **Project Structure**
- Keep a clear and consistent directory structure.
- Organize Markdown files in folders based on the sections they represent, such as `docs/`, `blog/`, and `src/`.
  
  **Example**:
  ```
  - /docs
    - getting-started.md
    - installation.md
  - /src
    - components/
    - css/
  - /blog
  ```

### 2. **Markdown Conventions**
- Use clear and meaningful headings:
  - `#` for page title, `##` for sections, `###` for subsections.
- Use backticks (`` ` ``) for inline code and triple backticks (``` ```) for code blocks.
- Use bullet points (`-` or `*`) for unordered lists and numbers (`1.`, `2.`) for ordered lists.
- Provide descriptive alt text for images.

  **Example**:
  ```markdown
  # Getting Started

  To install Docusaurus, use the following command:

  ```
  npm install docusaurus
  ```

  - Easy to use
  - Highly customizable
  ```

### 3. **React Component Conventions**
- Use **PascalCase** for React component names and **camelCase** for props and functions.
- Break down large components into smaller reusable components.
- Always define prop types using PropTypes or TypeScript interfaces.
  
  **Example**:
  ```jsx
  const Button = ({ onClick, label }) => {
    return <button onClick={onClick}>{label}</button>;
  };
  
  Button.propTypes = {
    onClick: PropTypes.func.isRequired,
    label: PropTypes.string.isRequired,
  };
  ```

### 4. **CSS & Styling**
- Prefer CSS Modules (Docusaurus supports this by default).
- Use **BEM naming convention** for CSS classes when not using modules.
- Avoid inline styles unless dynamic.
  
  **Example**:
  ```css
  .navBar__menuItem {
    color: #333;
    padding: 10px;
  }
  ```

### 5. **JavaScript/TypeScript Standards**
- Follow **ESLint** rules for consistent syntax.
- Use arrow functions (`const fn = () => {}`).
- Use `const` and `let` instead of `var`.
- Always use semicolons and avoid unnecessary whitespace.
  
  **Example**:
  ```javascript
  const fetchData = async () => {
    try {
      const response = await fetch('/api/data');
      const data = await response.json();
      return data;
    } catch (error) {
      console.error('Error fetching data:', error);
    }
  };
  ```

### 6. **Documentation Versioning**
- Use Docusaurus versioning feature for managing different documentation versions.
- Add clear version labels and descriptions for each version in the `versions.json` file.

### 7. **Git and Commit Message Guidelines**
- Follow Git best practices such as feature branching and clear commit messages.
- Use this format for commit messages:
  ```
  [Type]: Description of the change
  ```

  **Types**:
  - `feat`: A new feature
  - `fix`: A bug fix
  - `docs`: Documentation changes
  - `refactor`: Code refactoring

  **Example**:
  ```
  feat: Add new FAQ section to documentation
  fix: Correct typo in installation guide
  ```

### 8. **Prettier and ESLint Integration**
- Enforce code formatting and linting rules by adding Prettier and ESLint to the project.
  
  **Example Configuration in `.eslintrc.json`**:
  ```json
  {
    "extends": [
      "eslint:recommended",
      "plugin:react/recommended",
      "plugin:@typescript-eslint/recommended"
    ],
    "rules": {
      "semi": ["error", "always"],
      "quotes": ["error", "single"]
    }
  }
  ```

### 9. **Code Comments**
- Use comments sparingly and only when necessary to explain complex logic.
- Always prefer clear code over excessive comments.

  **Example**:
  ```jsx
  // This component renders a button with a label
  const Button = ({ label }) => <button>{label}</button>;
  ```

---

