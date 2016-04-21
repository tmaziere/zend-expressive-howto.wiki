# PSR-7
PSR-7 est une recommandation récente du [PHP-FIG](http://www.php-fig.org/psr/psr-7/)  qui décrit une interface commune pour représenter les **messages HTTP** :
- les requêtes (_request_) reçues par le serveur web
- les réponses (_response_) générées par le code en retour

Jusqu'ici, chaque framework implémentait sa propre abstraction de ces messages entrants et sortants. Désormais, il sera possible de suivre cette recommandation et d'implémenter du code interopérable. 

# Middleware
Un _middleware_ est une portion de code de type `callable`, typiquement une classe ou une fonction, capable de prendre en charge une _request_, d'effectuer des actions basées sur cette dernière, de compléter un objet _response_ et de le passer au _middleware_ suivant.

D'après la documentation de [_zend-stratigility_](https://github.com/zendframework/zend-stratigility/blob/master/doc/book/middleware.md), le composant sur lequel se base _Expressive_ pour supporter cette approche :
> Middleware is code that exists between the request and response, and which can take the incoming request, perform actions based on it, and either complete the response or pass delegation on to the next middleware in the queue.

ou, plus succinctement :

> Middleware are PHP callables that accept a request and response object, and do something with it.

Ces _middlewares_ sont ajoutés sous forme d'une chaîne (_Middleware Pipeline_) qui comprend :
- **en début de chaîne**, avec une forte priorité, les filtres, préprocesseurs, _middlewares_ d'authentification... qu'ils soient présents de manière permanente ou inclus seulement pour certaines routes.
- **en milieu de chaîne**, les middlewares internes dont la présence est obligatoire tels que `ApplicationFactory::ROUTING_MIDDLEWARE` et `ApplicationFactory::DISPATCH_MIDDLEWARE`
- **enfin** les _middlewares_ de moindre priorité, et notamment les gestionnaires d'erreurs

La classe `HelloWorld` suivante est un _middleware_ minimal qui ajoute du texte au corps de la _response_ `$res` :
```php
class HelloWorld
{
    public function __invoke($req, $res, $next)
    {
        $res->write('Hello, world!');
        return $res;
    }
}
```

