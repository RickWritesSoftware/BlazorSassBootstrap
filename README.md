# Blazor with Custom Bootstrap Using Sass

The stock Blazor web app template uses Bootstrap for styling, but it includes the precompiled CSS version of Bootstrap. This means that if you want to customize Bootstrap's styles, you have to override the CSS rules in your own stylesheet, which can be cumbersome and limited.  You also won't have access to the more granular color shades provided by the Sass version of Bootstrap.

This solution begins with a .NET 10 Blazor Web App using Global interactiveAuto render mode. It then replaces the precompiled Bootstrap CSS with the Sass source files, allowing for easier customization of Bootstrap's styles.

### You will need to have node installed on your machine to use this solution.

## Usage

1. Clone this repo into a local directory
1. In a terminal, navigate to the server project directory
1. Run `npm install` to install the required npm packages
1. Run `npm run build-css` to compile the Sass files into CSS
1. To enable hot-reloading of the CSS during development, run `npm run watch-css` in a separate terminal window
1. Run the Blazor app using `dotnet run` or from within your IDE
1. Update a style variable in the wwwroot/scss/custom.scss file and save
1. Sass should automatically recompile the CSS and refresh the browser to show your changes