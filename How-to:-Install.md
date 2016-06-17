## Step 1: Files
To install Espada copy espada.js or espada.min.js into your web application, usually these will go into the js/ folder.
Note: If you want to use the ES6 version copy over espada.es6.js or espada.es6.min.js into your web app usually into the j/ folder

Espada relies on JQuery so you will need to have that as well, if you want to use the provided version just copy over the vendor folder from the provided js/ directory.
***
## Step 2: HTML
In your index HTML code prepend <script src="path/to/espada.(min/es6).js"></script> to the top of the body make sure you include JSQuqery before Espada.
***
## Step3: Creating your App
Create a folder to hold all your app's config files/controllers/views in our example's we created a folder called "app".

Once that's done create a new javascript file, we used app.js once that's done all you have to do is open it and create an app.

Once you have your .js file you created open we need to first create our app you do so like this:

    var your_var_name = new Application("*Application Name*", "*Application Folder*");

Replace *Application Name* with the name of your Application, and replace *Application Folder* with your app's folder. (In the examples, we used "app")
***
## Step 4: Routes
After you've created your application (Yes that's actually all there is to it!) we just need to now setup our routes.
You can do that like this:
<pre>
    var routes = [
        {
            url: "/",
            (optional)controller: *Controller*,
            view: "*Application Folder*/views/your_html_or_php.(html/php)"
        }
    ];
</pre>
