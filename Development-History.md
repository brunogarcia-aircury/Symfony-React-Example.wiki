# Setting Up a New Symfony Application
Open up the terminal and run the command mentioned below to create a new project and install all the dependencies for a standard Symfony application:
```
composer create-project symfony/website-skeleton .
```

I get a error because composer expected a empty folder and I created the repository first, so I moved the content to other folder then I run the command when the installation has been completed then I moved back git files into project.

# Configure Symfony Encore, Install React and Other Dependencies
As pointed out above, I will use Webpack Encore in this tutorial to set up React for the application. Therefore, you must run the command mentioned below to install Webpack Encore, React and other dependencies:
```
composer require symfony/webpack-encore-pack
```
Then add react dependencies:
```
yarn add --dev react react-dom prop-types babel-preset-react @babel/preset-react@
yarn install
```
Once you are done with the configuration process, move on to the enabling of React in your application and also set up an entry point for Webpack Encore by navigating to ./webpack.config.js. Edit the file as shown below:
```
// webpack.config.js
// ...
 Encore
     // ...
     .enableReactPreset()
     // uncomment to define the assets of the project
     .addEntry('app', './assets/js/app.js');
```
# Make a easy Hello World web app
## • Create a Controller
In the terminal, run the command mentioned below to create a controller named DefaultController:
```
php bin/console make:controller Default
```
## • Create the react AppComponent 
It’s time to create the AppComponent. For this, you must open the app.js and paste the content mentioned below, in it:
```
import React from 'react';
import ReactDOM from 'react-dom';

class App extends React.Component {
    constructor() {
        super();

        this.state = {
            entries: []
        };
    }

    componentDidMount() {

    }

    render() {
        return (
            <h1>Hello World!!</h1>
        );
    }
}

ReactDOM.render(<App />, document.getElementById('root'));
```
## Display React Component Content
Navigate back to the default template generated for our application, include a div with an id of root. You will use it as React mount point. Edit the content of default/index.html.twig as shown below:
```
./templates/default/index.html.twig

{% extends 'base.html.twig' %}
```
## • Base Template
Edit the application’s base template and include the compiled JavaScript file in it. Compilation command will execute in the next step.
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}{% endblock %}</title>
    {% block stylesheets %}
        {{ encore_entry_link_tags('app') }}
    {% endblock %}
</head>
<body>
{% block body %}
    <div id="root"></div>
{% endblock %}
{% block javascripts %}
    {{ encore_entry_script_tags('app') }}
{% endblock %}
</body>
</html>
```

# Testing
Run:
``yarn run encore dev --watch``
and start symfony server ``symfony server:start``