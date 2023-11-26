# Motivation

- Sensation d'appartenir à plus qu'une entreprise
- Sensation d'aider plus qu'une entreprise
- Sensation d'oeuvrer pour la communauté
- Apprendre sur une technologie
- Être acteur des outils qu'on utilise
- Faire de son outil ce dont on rêvait

## Premières PR

### Première année de dev !
https://github.com/JetBrains/swot/pull/1705
### Deuxième année de dev
https://github.com/rectorphp/rector/pull/1041 => PR en doublon.. :(

![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/14da6450-0798-4000-b1fc-ff2d5b743a64)

https://github.com/rectorphp/rector/pull/1651
https://github.com/FriendsOfSylius/SyliusImportExportPlugin/pull/199

https://github.com/EasyCorp/EasyAdminBundle/pull/2998 => Compat vers PHP 7.4

### Troisième année
https://github.com/symfony/symfony-docs/pull/13701 => Ajout du @Ignore à la doc

### Quatrième & cinquième
https://github.com/symfony/symfony/pull/38007 => Ajout du AMQP**S**

https://github.com/symfony/symfony-docs/pull/14250 => et sa doc !

#### Ma préférée
https://github.com/symfony/symfony/pull/38257

![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/cb122761-bfa2-4f6a-8115-6dd6c5deb7ee)

![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/79246afb-2ab5-419d-bca0-192f193d031d)

https://github.com/symfony/symfony/pull/38321 => PR pour fix

https://github.com/symfony/symfony/issues/38320 => Explication du problème

https://github.com/EasyCorp/EasyAdminBundle/pull/4275 => Contrib doc

#### PHP 8 et Github Action
https://github.com/FriendsOfSymfony/FOSOAuthServerBundle/pull/675 => Upgrade PHP 8

https://github.com/FriendsOfSymfony/oauth2-php/pull/125 => Use github action, remove travis, drop phpunit 4 support and support PHP 8.0

### Et pour Sylius
![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/0da87e8a-0401-4452-babf-bde6c213a92a)

### "Vie active"
https://github.com/Sylius/Sylius/pull/14818 => Amélioration du SEO, investigation, collaboration
https://github.com/FriendsOfSylius

[SyliusImportExportPlugin](https://github.com/FriendsOfSylius/SyliusImportExportPlugin)
![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/12f8b950-144a-4c3d-a13b-ddb4f4c26a12)

### Bonus
https://github.com/RageCage64/is-even/pull/24 :D 
```PHP
<?php declare(strict_types=1);
function isEven(int $x) {
    return !($x & 1);
}
?>
```

## Total de PR closes

| Repo                                           | Nb  | Accepté |
| ---------------------------------------------- | --- | ------- |
| FriendsOfSylius/SyliusImportExportPlugin      | 10  | 8       |
| Sylius/*                                      | 10  | 2       |
| symfony/*                                     | 9   | 5       |
| api-platform/*                                | 6   | 6       |
| EasyCorp/EasyAdminBundle                      | 3   | 3       |
| JetBrains/swot                                | 3   | 2       |
| FriendsOfSymfony/oauth2-php                   | 2   | 1       |
| rectorphp/rector                              | 2   | 1       |
| sspooky13/yaml-standards                      | 2   | 1       |
| microsoft/winget-pkgs                         | 2   | 0       |
| lexik/LexikJWTAuthenticationBundle            | 2   | 0       |
| Dukecity/CommandSchedulerBundle               | 1   | 1       |
| brefphp/extra-php-extensions                  | 1   | 1       |
| symfony/flex                                  | 1   | 0       |
| monsieurbiz/SyliusRichEditorPlugin            | 1   | 0       |
| shopsys/coding-standards                      | 1   | 0       |
| symplify/package-builder                      | 1   | 0       |
| shopsys/shopsys                               | 1   | 0       |

53% de PR mergés !

### Les obstacles

- Le temps
  - loic = 132 PR merged sur sylius/, 20 min par jour
- Complexité
  - accompagnement
  - mais une vraie barrière !
- Peur du jugement
- Manque de documentation

## LA PR(s)

- Open collective APIP 2.7 : https://opencollective.com/api-platform/projects/27-lts

![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/1bb916fc-d4fc-4dd1-9ed3-4d7aac25e2df)

Première PR :
PHP cs fixer mais soyuka me dit que le code pourrait être cassé. Risky rules !

___
### CS : https://github.com/api-platform/core/pull/5905
![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/33d3140f-3227-4033-9185-062420ca5078)
___
### PHP STAN : https://github.com/api-platform/core/pull/5906
![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/12410163-7426-4f5e-be42-26dc01644f4d)
___
### PHP UNIT : https://github.com/api-platform/core/pull/5907
![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/a1a2e728-0776-4eaa-9e95-2bbeb2d8a821)
___
### PR behat : https://github.com/api-platform/core/pull/5953
![image](https://github.com/vasilvestre/opensource-slides/assets/17164385/0eabb0d4-a985-42ad-b35b-afde4956851a)
