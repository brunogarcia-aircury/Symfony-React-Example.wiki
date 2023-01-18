As pointed out above, I will use Webpack Encore in this tutorial to set up React for the application. Therefore, you must run the command mentioned below to install Webpack Encore, React and other dependencies:
```
composer require symfony/webpack-encore-pack
```
Then add react dependencies:
```
yarn add --dev react react-dom prop-types babel-preset-react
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
     .addEntry('js/app', './assets/js/app.js');
```
# Create a Controller
In the terminal, run the command mentioned below to create a controller named DefaultController:
```
php bin/console make:controller Default
```
# Create the react AppComponent 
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
            <h1>Hello World!!!</h1>
        );
    }
}

ReactDOM.render(<App />, document.getElementById('root'));
```
# Display React Component Content
Navigate back to the default template generated for our application, include a div with an id of root. You will use it as React mount point. Edit the content of default/index.html.twig as shown below:
```
./templates/default/index.html.twig

{% extends 'base.html.twig' %}
 
 {% block title %} Symfony React Starter {% endblock %}
 
 {% block body %}
     <div id="root"></div>
 {% endblock %}
```
# Base Template
Edit the application’s base template and include the compiled JavaScript file in it. Compilation command will execute in the next step.
```
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>{% block title %}Welcome!{% endblock %}</title>
    {% block stylesheets %}{% endblock %}
</head>
<body>
{% block body %}{% endblock %}
{% block javascripts %}

    <!-- Include the compiled script-->
    <script type="text/javascript" src="{{ asset('build/js/app.js') }}"></script>

{% endblock %}
</body>
</html>
```
Add babel preset: 
``yarn add @babel/preset-react@ --dev``
# Testing
Run:
``yarn run encore dev --watch``
and start symfony server ``symfony server:start``