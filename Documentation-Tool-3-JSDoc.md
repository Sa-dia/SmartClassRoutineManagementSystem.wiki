---
## `Author`: [Akila Nipo](Akila_Page)

---

## `JSDoc Documentation`

<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="check">
</p>

---
## `Introduction`
JSDoc is a documentation generator for JavaScript code.It provides a structured way to document code and generate API documentation. It helps developers understand how to use and integrate various parts of the codebase through descriptive comments and examples. JSDoc can be used for documenting functions, parameters, return values, components, and custom types, improving code readability and maintainability.

---

# `Why to choose JSDOC?`

---

## **`JSDoc vs. Docusaurus`**

<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="Image 1" width="45%" style="display: inline-block; margin-right: 5%;" />
  <img src="images/Docusaurus/docusaurus.PNG" alt="Image 2" width="45%" style="display: inline-block;" />
</p>



| Aspect                 | JSDoc                                                       | Docusaurus                                             |
|------------------------|-------------------------------------------------------------|--------------------------------------------------------|
| **Documentation Type** | **Automated - Dynamic**                                     | Manual - Static                                        |
| **Ideal Use Case**     | **API and code documentation**                              | Project guides, tutorials, user manuals                |
| **Updating**           | **Automatically updates with code**                         | Requires manual updates                                |

**Summary:** Choose **JSDoc** for code-level documentation and **Docusaurus** for project-level documentation.

---

## **`JSDoc vs. ESDoc`**

<p align="center">
  <img src="images/JSDoc/JSDoc_logo2.png" alt="Image 1" width="45%" style="display: inline-block; margin-right: 5%;" />
  <img src="images/EsDoc.png" alt="Image 2" width="25%" style="display: inline-block;" />
</p>

| Aspect                     | JSDoc                                                 | ESDoc                                                     |
|----------------------------|-------------------------------------------------------|-----------------------------------------------------------|
| **Community Support**      | **Strong, frequent updates**                          | Smaller community, less frequent updates                  |
| **Plugins & Extensibility**| **Highly extensible with a large ecosystem**          | Limited plugin support, less customizable                 |

**Summary:** **JSDoc** has a larger community and greater extensibility, making it a more versatile choice than **ESDoc**.

---

# `Basic Syntax`
JSDoc comments are written above functions, methods, classes, or any other code blocks you want to document. They start with ` /** ` and end with ` */ `.

---
- **`Documenting a Function`**

     JSDoc allows you to document functions, including their parameters, return types, and a description of what the function does. Here's an example:

     
   <p align="center">
      <img src="images/JSDoc/sum.png" alt="check"  width="450">
   </p>


- **`Fetch Data from an API`**

     The example shows how to use the fetchData function to fetch data from an `API` and handle both successful responses and errors.
   <p align="center">
      <img src="images/JSDoc/nodejs.png" alt="check"  width="450" height="450">
   </p>
  

- ## `See More`:  [Click Here](https://jsdoc.app/)
---

# `Tags and Types`

| **Tag**        | **Description**                                                                                                   |
|----------------|-------------------------------------------------------------------------------------------------------------------|
| **`@param`**   | Describes a function parameter, including its name and data type, and provides a brief description.                |
| **`@returns`** | Describes the return value of a function, including its data type and a brief description of what it returns.       |
| **`@example`** | Provides a code example demonstrating how to use the function or feature being documented.                        |
| **`@deprecated`** | Indicates that a function or feature is deprecated, typically including information about what to use instead. |
| **`@typedef`** | Defines a custom type or object schema, documenting its properties and their types.                              |

---

# `Installation`


- **`Prerequsite`**
     
     Before installing JSDoc, make sure **Node.js** is installed on your machine. 
    
     Installation Link: [`Click Here`](https://nodejs.org/en)

 ##      

To install JSDoc, one can choose between global and local installation:

- **`Global Installation`**

     To install JSDoc globally on local machine, use the following command. This allows you to run JSDoc from any directory.

     
   <p align="center">
      <img src="images/JSDoc/global_installation.png" alt="check">
   </p>
 ##

- **`Local Installation`**

     To install JSDoc locally within  project, use this command. This ensures it's only available in the project where it's installed.
   <p align="center">
          <img src="images/JSDoc/local_installation - Copy.png" alt="local">
   </p>

---

# `Generating Documentation`

Once installed, you can generate documentation by running JSDocs on your source files. 

  <p>For more: <a href="https://youtu.be/Nqv6UkTROak?si=JFzXwwpsNYIk7u4j" target="_target">Click</a>.</p>

- **`For Single File`**

    
   <p align="center">
      <img src="images/JSDoc/single_file_generation.png" alt="check">
   </p>

 ##
- **`For All Files in a Directory`**

 
  <p align="center">
      <img src="images/JSDoc/all_files_generation.png" alt="check">
   </p>


# `Generating Documentation(cont.)`
- The generated documentation will be placed in an **`out`** folder by default. 
- Open index.html inside this folder to view the documentation in your web browser._

<p align="center">
  <img src="images/JSDoc/out.png" alt="Image 1" width="400" hspace="20" />
  <img src="images/JSDoc/liveServer_indexhtml.png" alt="Image 2" width="400" hspace="20" />
</p>


---
# `A Quick Guide to Generate Documentation`


### `Step 1:` `Set Up Your Environment`

- Make sure **Node.js** is installed on your system. You can download it from [nodejs.org](https://nodejs.org/).

- Install **`jsdoc`** globally by running the following command:
   <p align="center">
      <img src="images/JSDoc/global_installation.png" alt="check">
   </p>

##

### `Step 2:` `Create Your JavaScript File`

- At first, create a JavaScript file named `Akila.js` and add the following code:

```javascript
/**
 * @author Akila Nipo
 */

/**
 * Adds two numbers together and returns the sum.
 * @param {number} n1 - The first value
 * @param {number} n2 - The second value
 * @returns {number} The summation of n1 & n2 i.e n1+n2
 */
function add(n1, n2) {
    return n1 + n2;
}
```
<p align="center"> <img src="images/JSDoc/akilajs.png" alt="Creating JavaScript File"  width="400" /> </p> 

##

### `Step 3:` `Generate Documentation Using JSDoc`

-  **`For a Single File`** : Open your terminal and run the following command to generate the documentation:

   <p align="center"> <img src="images/JSDoc/jsdocAkilajs.png" alt="Creating JavaScript File"/> </p> 

- **`For All Files in a Directory`**

 
  <p align="center">
      <img src="images/JSDoc/all_files_generation.png" alt="check">
   </p>

##

### `Step 4:` `Locate the Generated HTML File`

- After running the command, an **`out`** folder will be created containing an HTML file named  **`Akila.js.html`**.

<p align="center"> <img src="images/JSDoc/openingliveserver11.png" alt="Creating JavaScript File"  width="400"/> </p> 

##

### `Step 5:` `Open the HTML File with Live Server`

- Open the **`Akila.js.html`** file using Live Server to view the documentation.

<p align="center"> <img src="images/JSDoc/generatedDocumentation.png" alt="Creating JavaScript File" /> </p> 

---
## `Some JSDoc Plugins`
---
### i) `JSDoc Default Plugins`:

- **Markdown Support** : Converts JSDoc _comments into Markdown_, making documentation easy to read and share, especially on platforms like _****GitHub.****_
Click [**jsdoc/plugin-markdown**](https://github.com/jsdoc/jsdoc)

- **JSDoc GitHub Action**: [**JSDoc GitHub Action**](https://github.com/andstor/jsdoc-action)

---

### ii) `Community Plugins`:
- **JSDoc-to-Markdown**: - Converts JSDoc comments into **`Markdown files`**, which can be used to generate **`README files`** or other documentation formats. Click [**jsdoc-to-markdown**](https://github.com/jsdoc2md/jsdoc-to-markdown) 


---

### iii) `Templates`:
JSDoc provides a range of customizable templates that enhance documentation quality and usability, improving readability and user experience for API documentation.

-  [**JaguarJS**](https://github.com/davidshimjs/jaguarjs-jsdoc)
-  [**DocStrap**](https://github.com/docstrap/docstrap)
-  [**JSDoc3Template**](https://github.com/DBCDK/jsdoc3Template)
-  [**Minami**](https://github.com/Nijikokun/minami)
-  [**Docdash**](https://github.com/clenemt/docdash)
-  [**TUI JSDoc Template**](https://github.com/nhnent/tui.jsdoc-template)
-  [**Better-Docs**](https://github.com/SoftwareBrothers/better-docs)
-  [**More JSDoc Templates**](https://github.com/jsdoc/jsdoc?tab=readme-ov-file)


---
---

## `References`:[Click Here](https://medium.com/@martink_rsa/js-docs-a-quickstart-guide-da6ce5df4a73)
***
