# igalileo/coding-standard

Coding standard pro PHP projekty Galileo Corporation s.r.o. Jde o sadu pravidel pro
[PHP_CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer), která vychází ze standardů
[Symfony (Escapestudios)](https://github.com/djoos/Symfony-coding-standard) a
[Slevomat](https://github.com/slevomat/coding-standard).

## Požadavky

| Balíček                                   | Verze   |
|-------------------------------------------|---------|
| PHP                                       | >= 8.4  |
| `squizlabs/php_codesniffer`               | ^4.0    |
| `escapestudios/symfony2-coding-standard`  | ^3.18   |
| `slevomat/coding-standard`                | ^8      |

## Instalace

```bash
composer require --dev igalileo/coding-standard
```

Standard se v PHP_CodeSniffer zaregistruje automaticky pod názvem `Galileo` přes plugin
`dealerdirect/phpcodesniffer-composer-installer`. Composer se při první instalaci zeptá, zda plugin
povolit — povolte ho, případně ho přidejte do `composer.json` projektu:

```json
{
    "config": {
        "allow-plugins": {
            "dealerdirect/phpcodesniffer-composer-installer": true
        }
    }
}
```

Zda je standard dostupný, ověříte příkazem:

```bash
vendor/bin/phpcs -i
# The installed coding standards are ... Galileo, Symfony and SlevomatCodingStandard
```

## Použití

Kontrola kódu:

```bash
vendor/bin/phpcs --standard=Galileo src/
```

Automatická oprava toho, co jde opravit:

```bash
vendor/bin/phpcbf --standard=Galileo src/
```

### Konfigurace v projektu

Doporučujeme v kořeni projektu vytvořit `phpcs.xml.dist`, aby se standard a kontrolované cesty nemusely
zadávat na příkazové řádce:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ruleset xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="vendor/squizlabs/php_codesniffer/phpcs.xsd">

    <arg name="colors"/>
    <arg value="p"/>

    <file>src/</file>
    <file>tests/</file>

    <rule ref="Galileo"/>
</ruleset>
```

Pak stačí spustit `vendor/bin/phpcs`, resp. `vendor/bin/phpcbf`.

## Hlavní pravidla

Kompletní sada pravidel je v [`Galileo/ruleset.xml`](Galileo/ruleset.xml). Výběr nejdůležitějších:

- **Základ:** standard `Symfony` bez pravidel pro Yoda podmínky, mezery kolem konkatenace, pořadí
  metod podle viditelnosti a zápis argumentů funkcí.
- **Délka řádku:** maximálně 120 znaků (tvrdý limit, jde o error).
- **Struktura třídy** (`SlevomatCodingStandard.Classes.ClassStructure`) v pořadí: `use` traitů, enum
  cases, konstanty, properties (public → protected → private), konstruktor, statické konstruktory,
  metody (public → protected → private, v rámci viditelnosti static/abstract/final před ostatními),
  destruktor.
- **Prázdné řádky:** žádný prázdný řádek za otevírací a před zavírací závorkou třídy; prázdný řádek
  před a za řídicími strukturami (`if`, `foreach`, `try`…) a příkazy `return`, `throw`, `continue`,
  `yield`.
- **Pole:** trailing comma u víceřádkových polí.
- **Namespaces a `use`:** jeden namespace v souboru, žádné group use, žádné nepoužité `use`
  (prohledávají se i anotace), žádné zbytečné aliasy.
- **Typy:** krátké typy (`int`, `bool`), `null` na konci union typu, nullable typ u parametru s výchozí
  hodnotou `null`, typy u properties.
- **Proměnné:** zákaz superglobálních proměnných (`$_GET`, `$_POST`, `$_SERVER`…), nepoužitých
  a zbytečných proměnných a duplicitního přiřazení.
- **Další:** zákaz `empty()`, preferovaný null coalescing (`??`) a krátký ternární operátor (`?:`),
  statické closures, `new` vždy se závorkami, nowdoc místo heredocu bez proměnných.

Pouze jako **warning** se hlásí: Yoda porovnání (`RequireYodaComparison`), identické porovnání
(`===`), camelCase názvy metod a proměnných, nepoužité parametry funkcí a shoda názvu třídy s cestou
k souboru.

## Vývoj

```bash
composer install
vendor/bin/phpcs --standard=Galileo/ruleset.xml cesta/k/souboru.php
```

Změny pravidel se dělají v `Galileo/ruleset.xml`. Před vydáním nové verze ověřte standard na
reálném projektu, protože nově vynucená pravidla mohou v projektech způsobit nové chyby.

## Licence

MIT, viz [LICENCE](LICENCE).
