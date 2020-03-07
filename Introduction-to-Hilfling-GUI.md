Hilfling-gui is a gui compenent library that we can use in different web projects. It is written in React TypeScript, and storybook is used in order to document and display the different components.

## CSS
This project uses [CSS Modules](https://github.com/css-modules/css-modules). A CSS Module is a CSS file in which all class names and animation names are scoped locally by default. Because we are using a CRA (create-react-app) in our frontend application (this project is set up from scratch), we need to name our css files with [name].module.css.

Using CSS modules is easy, and does not require much setup. This is how it is done:

1. Create a normal CSS file and name it [name].module.css
2. Add CSS classes to this file. Any valid CSS class is acceptable, but name it by camelCase for classes with more than one word.
3. Import the module you have created from within your component, like this: `import styles from "./name.module.css`.
4. To use a class defined in your module, just refer to it as a normal property from the styles object, like `<header className={styles.header}>...</header>`
5. When your application runs, the class names in the rendered DOM will be automatically [mangled](https://en.wikipedia.org/wiki/Name_mangling) to prevent global conflicts. The runtime name will be something like name-header__23x42z5, instead of just header for example.

Another thing worth noticing, is that in the root folder, there is a file of specific importance 

> copy-css-files.bash 

What this file does, is that in copies all the css files and includes it into the folder being published into npm. Without this file, the css files would be excluded, as the typescript compiler does not include the files.

