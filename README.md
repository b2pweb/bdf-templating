# Bdf Templating

Moteur de templates PHP natif (`.html.php`) avec layouts, helpers et extensions, intégrable dans Symfony via un bundle.

## Installation

```bash
composer require b2pweb/bdf-templating
```

Prérequis : PHP 8.1+.

## Mise en place dans Symfony

### 1. Enregistrer le bundle

```php
// config/bundles.php
return [
    Symfony\Bundle\FrameworkBundle\FrameworkBundle::class => ['all' => true],
    // ...
    Bdf\Templating\Bundle\BdfTemplatingBundle::class => ['all' => true],
];
```

### 2. Configuration (optionnelle)

Toutes les clés ont une valeur par défaut :

```yaml
# config/packages/bdf_templating.yaml
bdf_templating:
    template_directory: '%kernel.project_dir%/templates' # dossier des templates
    default_layout: 'base'                               # layout utilisé par $this->extend(self::LAYOUT)
    helper_namespaces: []                                # namespaces de recherche des helpers par nom
    test: false                                          # true => EngineInterface pointe sur TestEngine

when@test:
    bdf_templating:
        test: true
```

### 3. Déclarer ses helpers et extensions

```yaml
# config/services.yaml
services:
    _defaults:
        autowire: true
        autoconfigure: true

    App\:
        resource: '../src/'
```

- **Helpers** : toute classe implémentant `Bdf\Templating\Helpers\HelperInterface` et chargée comme service avec `autoconfigure` est automatiquement déclarée auprès du moteur, sous le nom retourné par `getName()`. Ses dépendances sont injectées par le conteneur.
- **Extensions** : n'importe quel service tagué `bdf.templating.extension`, via l'attribut `#[AutoconfigureTag('bdf.templating.extension')]` sur la classe. Ses méthodes publiques deviennent directement appelables sur `$this` dans les templates.

## Utilisation

### Contrôleur

Injecter `Bdf\Templating\EngineInterface` et appeler `render()` avec le nom du template (sans extension, `.html.php` est ajouté automatiquement) :

```php
namespace App\Controller;

use Bdf\Templating\EngineInterface;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class HomeController
{
    #[Route('/hello/{name}', name: 'hello')]
    public function hello(EngineInterface $engine, string $name): Response
    {
        return new Response($engine->render('hello', ['name' => $name]));
    }
}
```

### Templates

Le layout, `templates/base.html.php` :

```php
<!DOCTYPE html>
<html>
<head>
    <title><?= $this->e($this->title ?? 'Mon site') ?></title>
    <?= $this->css()->render() ?>
</head>
<body>
    <a href="<?= $this->url('hello', ['name' => 'world']) ?>"><?= $this->_('Home') ?></a>

    <?php $this->parts()->output(); // contenu du template enfant ?>

    <?= $this->js()->render() ?>
</body>
</html>
```

La page, `templates/hello.html.php` :

```php
<?php
/** @var \Bdf\Templating\PhpEngine&\App\Templating\AppExtension $this */
$this->extend(self::LAYOUT); // ou $this->extend('base')
$this->css()->add('hello.css');
?>
<h1><?= $this->_('Hello %s!', $this->e($this->name)) ?></h1>
<p><?= $this->greet()->hello($this->name) ?></p>
<p>Généré le <?= $this->now() ?></p>
```

Dans un template :

- les paramètres passés à `render()` sont accessibles via `$this->nom` ;
- `$this->e()`, `eAttr()`, `eJs()`, `eUrl()`, `eCss()` échappent les valeurs ;
- `$this->extend()` définit le layout, `$this->partial('fichier.part.php')` inclut un sous-template ;
- `$this->parts()->open('nom')` / `close()` / `output('nom')` définissent et affichent des blocs nommés.

### Créer un helper

Un helper est un objet avec état, accessible via `$this->{getName()}()` :

```php
namespace App\Templating;

use Bdf\Templating\Helpers\HelperInterface;
use Symfony\Component\HttpFoundation\RequestStack;

final class GreetingHelper implements HelperInterface
{
    public function __construct(
        private readonly RequestStack $requestStack,
    ) {}

    public function getName(): string
    {
        return 'greet'; // => $this->greet() dans les templates
    }

    public function hello(string $name): string
    {
        $route = $this->requestStack->getCurrentRequest()?->attributes->get('_route');

        return sprintf('Hello %s, depuis la route "%s"', $name, $route);
    }
}
```

Implémenter `Bdf\Templating\Helpers\ResettableHelperInterface` pour réinitialiser l'état du helper à la fin de chaque rendu.

### Créer une extension

Une extension expose ses méthodes directement sur `$this` :

```php
namespace App\Templating;

use Symfony\Component\DependencyInjection\Attribute\AutoconfigureTag;

#[AutoconfigureTag('bdf.templating.extension')]
final class AppExtension
{
    public function now(string $format = 'd/m/Y H:i'): string
    {
        return (new \DateTimeImmutable())->format($format); // => $this->now() dans les templates
    }
}
```

L'attribut `#[AutoconfigureTag]` ajoute le tag `bdf.templating.extension` : il suffit que la classe soit chargée comme service avec `autoconfigure: true`, sans rien ajouter dans `services.yaml`.

### Helpers et extensions fournis

| Nom | Type | Usage |
|---|---|---|
| `parts()` | helper | blocs nommés et contenu du layout |
| `css()` / `js()` | helper | collecte et rendu des balises `<link>` / `<script>` (utilise `symfony/asset` si présent) |
| `_()`, `_n()` | extension | traduction (`symfony/translation`) |
| `url()`, `absoluteUrl()`, `basePath()`… | extension | génération d'URL (`symfony/routing`) |
| `session()`, `flash()` | extension | session et messages flash |
| `fragment()`, `controller()` | moteur | rendu de sous-contrôleurs (fragments Symfony) |

## Licence

MIT
