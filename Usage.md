## Controller
### Controller class
Create a new class in `src/*/Controller` that extends the base `Controller` class ([`src/Core/Controller/Controller.php`](/awurth/Slim/blob/master/src/Core/Controller/Controller.php))

``` php
// src/Blog/Controller/ArticleController.php

namespace App\Blog\Controller;

use App\Core\Controller\Controller;

class ArticleController extends Controller
{
}
```

### Register in the container
``` php
// app/controllers.php

$controllers = [
    // ...
    'blog.article.controller' => 'App\Blog\Controller\ArticleController'
];
```

### Add a controller action
Create a method in your controller class, with the `Request` as the first argument, the `Response` as the second argument, then the route placeholders as separate arguments (and not in an `$args` array)

``` php
// src/Blog/Controller/ArticleController.php

use Slim\Http\Request;
use Slim\Http\Response;

// ...

public function getArticle(Request $request, Response $response, $id)
{
}
```

If you want the default behavior, remove the following lines from [`app/handlers.php`](/awurth/Slim/blob/master/app/handlers.php)

``` php
$container['foundHandler'] = function () {
    return new RequestResponseArgs();
};
```

## Routing
You can add routes in `app/routes.php` directly or include an other routing file

``` php
// app/routes.php

require __DIR__ . '/../src/Blog/Resources/config/routes.php';
```

``` php
// src/Blog/Resources/config/routes.php
$app->group('/blog', function () {
    $this->get('/article/{id}', 'blog.article.controller:getArticle')->setName('get_blog_article');
});
```

## Templating
### Add Twig path
We created a new "module" for our Blog where we'll want to add templates, but Twig does not know where to find those templates, so we have to tell it. To do so, we just add a Twig path in the main configuration file ([`app/config/config.yml`](/awurth/Slim/blob/master/app/config/config.php)). Templates are not PHP classes so we put them in the `Resources` directory of our Blog module:
``` php
// app/config/config.php

return [
    // ...

    'twig' => [
        'path' => [
            // ...
            'Blog' => $container['root_dir'] . '/src/Blog/Resources/templates'
        ]
    ],

    // ...
];
```

### Render from the controller
``` php
// src/Blog/Controller/ArticleController.php

use Slim\Http\Request;
use Slim\Http\Response;

// ...

public function getArticle(Request $request, Response $response, $id)
{
    $articles = Article::find($id);

    return $this->twig->render($response, '@Blog/Article/show-article.twig', [
        'article' => $article
    ]);
}
```

### Create the template
``` twig
{# src/Blog/Resources/templates/Article/show-article.twig #}

{# Extend the base layout from 'src/Core/Resources/templates/layout.twig' #}
{% extends '@Core/layout.twig' %}

{% block title %}{{ parent() }} - Blog article{% endblock %}

{% block body %}
    <div class="ui container">
        {# Display your articles here #}
    </div>
{% endblock %}
```