Not only Wordpress, even the plugins that extend WordPress rely on wp_head() to place their scripts and styles inside the <head> element. Every plugin that uses CSS or Javascript to style and modify the frontend output would be broke if there is no wp_head() inside the active theme's header.php file.

So, how does the wp_head() work? How it allows us "the theme developers" and "the plugin developers" to inject code into the <head> element? 

These are the very important questions that you should ask yourself to develop better and usable WordPress themes and when you have questions like that, the only place where you can find the correct answer is the source code of the core WordPress files. 

It not only helps you understand how the WordPress works, but it also helps you make better decisions based on the situation. So, without further ado, let's take a peek into the source code of the wp_head() function.

"Alright, how exactly do we the source code of a predefined WordPress function?"

Fair Question! You can read any WordPress function's source code in easy two ways:

1) Google the Function name and look for developer.wordpress.org result. Trust me, this is the quickest and trustworthy way.



2) Use your code editor and search for "function wp_head()". Now, it is important that you put the word function because we are looking for the function definition. Anyway, It can be found inside the wp-includes directory. Common go ahead, I am not going anywhere :P

Did you find it? Anyway, here is the source code of wp_head() function:


function wp_head() {
    /**
     * Prints scripts or data in the head tag on the front end.
     *
     * @since 1.5.0
     */
    do_action( 'wp_head' );
}
"Wait! It only has a single executable line. How is that soo powerful?"

do_action( 'wp_head' );

Well, if you notice, that single piece of code is telling us something. Look at the function name, It says do action. Look at the comment above it. It says "Prints scripts or data in the head tag on the front end."

This is WordPress way of telling us "Hey! I am giving you a chance to perform an action here, at this very position. That means you can execute your own code which can either output some HTML markup or some data at this very position, and you can even write some complicated code which modifies the way I behave. "

Simply put, do_action('wp_head') is an Action Hook.

WordPress Action Hooks
WordPress provides us Action Hooks at certain points of its running/execution to give us the ability to extend or modify the core functionality of the WordPress itself and it does so by allowing us to take actions at those certain points. 

do_action('wp_head') is the simplest example of a WordPress Action Hook. It allowed us to take an action while WordPress is putting together the final <head> element. 

Now, you don't have to say do action wp head action hook if you are having a conversation with your fellow developer. Every Action Hook is called with its name. So, You can just say "Hey! wp head action hook is awesome!"

And, wp head action hook is just one out of 200+ action hooks. WordPress gives you the ultimate control over its ecosystem by providing an action hook at every corner.And this is the reason why WordPress plugins exist. If it is not for Action Hooks, none of the plugins in the WordPress Plugin repository would exist.

"So, how do we take an action anyway?" 

A WordPress Action
An action is nothing but a bunch of custom PHP code which either outputs or modifies some HTML markup or some data or you can even send an email using the popular wp_mail(). We generally wrap this custom code inside a function definition.

The below function definition is the simplest example of an action. The only responsibility of the below action is to output Google Analytics Code. 

<?php
function nd_dosth_add_google_analytics_code_to_head() { ?>
    <!-- Google Analytics -->
    <script>
        (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
        (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
        m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
        })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

        ga('create', 'UA-XXXXX-Y', 'auto');
        ga('send', 'pageview');
    </script>
    <!-- End Google Analytics -->
<?php }



add_action() does the job of linking an Action Hook with our Action so that we can execute our action at the right time and place
Finally, we use add_action() function to hook/attach an action like to an Action Hook like 'wp_head'. All you have to do is provide the name of the Action Hook as the first parameter and an Action as the second parameter.

add_action( 'wp_head', 'nd_dosth_add_google_analytics_code_to_head', 10);

Internally, WordPress uses Action Hooks too
Yes, WordPress is utilizing the  do_action( 'wp_head' ) function to generating the favicon markup if we uploaded the favicon and this makes me curious. If WordPress is able to do that, so do we! right? And, there are many things that we might want to put inside the <head> element. For example:

You may have to add Google Analytics code right before the closing </head> tag as per your client's request
You want to include common Stylesheets and Javascript.
You can write a custom plugin which adds social sharing meta tags like <meta name="twitter:card" content="summary">
And so on...
Let's try out Action Hooks


Now, Let's go ahead and see it in live action. We'll be outputing the Google Analytics code to the <head> element.

Open up the functions.php file inside the nd-dosth theme and put the following code in it.

<?php
add_action( 'wp_head', 'nd_dosth_add_google_analytics_code_to_head', 10 );
function nd_dosth_add_google_analytics_code() { ?>
    <!-- Google Analytics -->
    <script>
        (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
        (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
        m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
        })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

        ga('create', 'UA-XXXXX-Y', 'auto');
        ga('send', 'pageview');
    </script>
    <!-- End Google Analytics -->
<?php }
"Hey! You have put add_action()function first followed by the function definition. Are you sure this is the correct order?"

As long as our custom function definition and the add_action()function stays inside functions.php file, the order doesn't really matter. You'll learn the reason behind it in a moment.

And if we open up the home page of the website (http://localhost:8888/dosth) and if we view the page source, the Google Analytics Code is indeed getting outputted into the <head> element. 



We can attach an unlimited number of actions to a single Action Hook and we can certainly control their execution order with the priority parameter


We can attach any number of actions to a single Action Hook. There is no limit. All the actions are processed by WordPress based on the priority that we have provided for an individual action. An Action with Priority 1 will be executed first and an action with priority 999 will be executed last. If two actions have the same priority, WordPress will execute the actions in the order it found them.

You can specify the priority of an individual action by filling the third parameter of add_action() function. For example, in the below code, the priority of the action is 10.

add_action( 'wp_head', 'nd_dosth_add_google_analytics_code_to_head', 10 );

Common, let's try out the priority parameter. This time, let's add some basic styles right after the Google Analytics code.

Because the priority of action which is printing the Google Analytics code is 10, we should use a number that is higher than 10. So, you can any number that is higher than 10. For example, 11, 12, 99 or you can even take the liberty and go for 999. It's a liberal world I say!

So, put the following code anywhere inside the functions.php file. The position doesn't really matter because you are controlling the order of execution using the priority parameter.


add_action( 'wp_head', 'nd_dosth_add_css_styles_to_head', 11 );
function nd_dosth_add_css_styles_to_head() { ?> 
    echo '<style>body{ background-color:teal }</style>';  
<?php }
If you notice, I went with the priority of 11.

Now, let's go back to the Homepage in the browser and view the page source.



The priority parameter is indeed working. In fact, to prove the point that order doesn't really matter. I have put the above code at the beginning of functions.php file.

Also, if you notice, WordPress is printing out the Favicon markup at the very end, that means out of all the actions that are attached to the wp_head Action Hook, the action which is generating the favicon markup has the least priority. Of course, you can still take control and print some markup right above the closing </head> tag. All you have to do is play with the priority number.

Here is my final functions.php file for this lesson:


<?php
add_action( 'wp_head', 'nd_dosth_add_css_styles_to_head', 11 );
function nd_dosth_add_css_styles_to_head() { ?> 
    echo '<style>body{ background-color:teal }</style>';  
<?php }

add_action( 'wp_head', 'nd_dosth_add_google_analytics_code_to_head', 10 );
function nd_dosth_add_google_analytics_code_to_head() { ?>
    <!-- Google Analytics -->
    <script>
        (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){
        (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),
        m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)
        })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');

        ga('create', 'UA-XXXXX-Y', 'auto');
        ga('send', 'pageview');
    </script>
    <!-- End Google Analytics -->
<?php }
Also, if you notice, both the above actions are echoing out some markup to the <head> element. But they are doing so using two different PHP ECHO techniques. There might be some performance trade-offs between them, but, at the end of the day, it is all about code readability. 

I prefer the latter (the Google Analytics function definition in the above code) because it is more clean, readable and it allows you to write the markup without worrying about the quotes.

More examples of an Action Hook

wp_footer Action Hook
The action hooks names are always self-descriptive. Just like wp_head, this action hook will let us take an action when WordPress is putting together the Footer of the website. This action hook is commonly used for including the Javascript in the footer.

publish_post Action Hook
This action hook will let us run some PHP code as soon as we publish a post. 

Not all action hooks will let us output markup. Some of the action hooks are generally used to communicate with a third party API like Twitter or add more user roles to the WordPress admin area. 

The publish_post action hook is the best example of the API communication scenario. We usually use put this action hook to use when the author wants to tweet about the post as soon as it got published.

And, the list goes on and on. In fact, action hooks are divided into more than a dozen categories. Take a peek at them by visiting the WordPress codex's Action Reference page.

Get it?

Still confused? Sorry, my bad!

Understanding the WordPress execution flow could make it more clear
Don't worry. Let's bust the confusion by understanding the execution flow of WordPress at a highly simplified level by omitting all the unnecessary details like the existence of a child theme and some internal tasks:

1) It all starts with a user accessing our website's homepage in the browser

http://localhost:8888/dosth

2) As soon as the user hits enter, the browser does its job and sends the request to the server asking for the home page.  

3) The server receives the request and starts executing the WordPress core starting with the index.php file in the root directory:

Application/MAMP/htdocs/dosth/index.php for MAC/MAMP users
C:/wamp/www/dosth/index.php for windows/wamp users
From here onwards, WordPress takes the control. 

4) WordPress connects to the database server and continues to load up and go through the individual internal files.

5) Once all the core WordPress files are loaded, WordPress will then load all the plugins.

6) Once the plugins are loaded, WordPress will then load the active theme's functions.php file before any other template file that contains HTML markup. It does so because all the custom code which adds additional features to the theme goes inside the functions.php file.

In our case, the active theme is wp-content/themes/nd-dosth.

Alright, Back to the topic at hand. So, as soon as WordPress loads up the functions.php file, it goes it through line-by-line and figures out that there is an add_action() function call.

add_action( 'wp_head', 'nd_dosth_add_google_analytics_code_to_head', 10 );

As soon as it understands the above function, it looks for the function definition of the 'nd_dosth_add_google_analytics_code' inside the functions.php file. If it fails to find one, it throws a warning like this:



But in our case, we placed the function definition of nd_dosth_add_google_analytics_code() function right after the add_action('wp_head','nd_dosth...)



So, WordPress finds the function definition and it memorizes that "Oh! the theme developer is trying to perform an action inside the  <head> element and I need to execute nd_dosth_add_google_analytics_code() function as soon as I execute the do_action( 'wp_head' ) function". 

If you are coming from the world of Javascript, the nd_dosth_add_google_analytics_code() function is just a callback function which will get executed when WordPress comes across and executes the do_action( 'wp_head' ) function.

Note: At this phase of WordPress execution, WordPress has not yet touched the template files like header.php or frontpage.php. So, it has no clue when and where it will find do_action( 'wp_head' ) function call.

7) WordPress continues its journey by parsing the URL. After parsing the URL, it figures out that the user is trying to access the Homepage of the website and then it loads the front-page.php file and starts processing it to generate the final webpage markup.

8) While processing the front-page.php file, it first line it finds is the get_header() function and executes it.



The Primary purpose of the get_header() function is to load up header.php file from the active theme.

So, once the WordPress loads up the header.php file and starts processing it, it comes across the wp_head() function and executes it.



Pro Realization: Remember, by the time WordPress starts processing the template files like header.php file, it has already loaded and processed all the core files, plugin files, and our active theme's functions.php file. 

So the functions definitions like get_header(),language_attributes() and wp_head() are already loaded and we can execute them directly. Remember? at the early stages of the course, I said that WordPress comes with a lot of predefined functions and all we have to do is use them inside our theme without worrying about their scope. Get it now?

9) As soon as WordPress executes the  wp_head() function, it will run into the  do_action('wp_head') function and realizes that 

"Oh! There we go. I finally came across the do_action('wp_head') function and its time to execute all the functions that hooked into it. "

WordPress stores all the functions that must be executed at this point in an array and it goes through it one by one and executes all of them. 

 And nd_dosth_add_google_analytics_code_to_head() function is one of them. So it will execute this function. 

10) As soon as it executes the nd_dosth_add_google_analytics_code() function, it outputs the Google Analytics code inside the <head> element and comes back to the front-page.php file as it reached the end of header.php file.

11) Once WordPress is back to the front-page.php file, it will process the rest of the file and sends the final markup to the browser.

12) Finally, the browser renders the markup to the user.

That's it. You've come a long way. Now you know almost everything about the WordPress Action Hooks. In the next lesson, we will use this knowledge to efficiently include our style.css file into the head element. 

Things will speed up from here on! Get Ready!

