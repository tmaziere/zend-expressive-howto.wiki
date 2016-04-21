# PSR-7 ?
PSR-7 est une recommandation récente du [PHP-FIG](http://www.php-fig.org/psr/psr-7/)  qui décrit une interface commune pour représenter les **messages HTTP** :
- les requêtes (_request_) reçues par le serveur web
- les réponses (_response_) générées par le code

Jusqu'ici, chaque framework implémentait sa propre abstraction de ces messages entrants et sortants. Désormais, il sera possible de suivre cette recommandation et d'implémenter du code interopérable. 

# Middleware
