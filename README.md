# faker-egy-names (PHP)

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/AbdullahAfifyKhalil?frequency=one-time)

Faker provider for Egyptian names. Same idea as the [Python companion](https://pypi.org/project/faker-egy-names/) `0.1.2`: it does not invent a first name and a last name. Every call runs the egy-names `0.3.6` `generate()` rules — grounded patronymic chains from the 44,626-lemma book.

The engine is [`afify/egy-names`](https://packagist.org/packages/afify/egy-names). This companion (`0.1.3`) ships a generate-only catalog so Faker tests do not load the full book. Offline. Product page: [afify.co/egy-names](https://afify.co/egy-names). Story: [The Secret Code of Egyptian Names](https://medium.com/@abdullah.afify/the-secret-code-of-egyptian-names-how-we-engineered-a-14-dimensional-nlp-engine-5205db7f04f4).

## Install

```bash
composer require afify/faker-egy-names:^0.1.3
```

Packagist: [`afify/faker-egy-names`](https://packagist.org/packages/afify/faker-egy-names) `0.1.3`.

From this monorepo:

```json
{
  "repositories": [
    {
      "type": "path",
      "url": "faker-egy-names-php"
    }
  ],
  "require": {
    "afify/faker-egy-names": "@dev"
  }
}
```

Requires PHP 8.1+ and [FakerPHP](https://fakerphp.github.io/).

## Use

```php
require 'vendor/autoload.php';

$fake = egyptian_faker();

// Coherent chain (use this for one person)
$name = $fake->egyptian_name(gender: 'female', religion: 'muslim');
echo $name->ar;       // يارا عادل فاروق الشناوي
echo $name->en;       // Yara Adel Farouk El Shenawy
print_r($name->parts_ar);

// Slot helpers — each call generates a new chain
$fake->egyptian_full_name();              // English full name
$fake->egyptian_full_name('ar');          // Arabic full name
$fake->egyptian_full_name(lang: 'both');  // [ar, en]
$fake->egyptian_person(gender: 'male');
$fake->egyptian_father();
$fake->egyptian_grandfather();
$fake->egyptian_family();
```

Or:

```php
use Afify\FakerEgyNames\Provider;
use Faker\Factory;

$fake = Factory::create();
$fake->addProvider(new Provider($fake));
$fake->seed(1);
$fake->egyptian_full_name(religion: 'christian', length: 4, seed: 1);
```

`$fake->seed(n)` is honored unless you pass `seed:` yourself. FakerPHP seeds process-wide `mt_srand` (not an instance RNG). Reseed immediately before a call if two generators must match. An explicit `seed:` argument is independent of that. CamelCase aliases (`egyptianName`, `egyptianFullName`, …) do the same work. Seeds are not aligned with the Python companion.

## Methods

| Method | Returns |
| :--- | :--- |
| `egyptian_name(...)` | `GeneratedName` (`ar`, `en`, `parts_ar` / `partsAr`, `parts_en` / `partsEn`) |
| `egyptian_full_name($lang = 'en', ...)` | Full patronymic string, or `[ar, en]` when `$lang === 'both'` |
| `egyptian_person($lang = 'en', ...)` | Slot 1 — the person |
| `egyptian_father($lang = 'en', ...)` | Slot 2 — father |
| `egyptian_grandfather($lang = 'en', ...)` | Slot 3 — grandfather |
| `egyptian_family($lang = 'en', ...)` | Final clan / toponymic surname |

Shared arguments (passed through to `generate()`):

`gender`, `religion`, `length`, `family_name`, `frequency`, `seed`

`$lang` is `"en"`, `"ar"`, or `"both"`. There is no `firstName` / `lastName` mapping. That flattening is what this library exists to avoid.

Slot helpers on separate calls are **not** the same person. For one fixture, call `egyptian_name()` once and read `parts_ar` / `parts_en`.

## Support

`faker-egy-names-php` is 100% free, MIT-licensed, and offline-first — built by **[Afify Enterprises](https://afify.co)**.

If `faker-egy-names-php` has been useful to you and you would like to say thank you, optional **[one-time](https://github.com/sponsors/AbdullahAfifyKhalil?frequency=one-time)** or **[monthly](https://github.com/sponsors/AbdullahAfifyKhalil)** sponsorship is open on GitHub Sponsors — completely voluntary, with no perks, obligations, or promises attached.

[![One-Time Support](https://img.shields.io/badge/One--Time%20Support-%E2%9D%A4%20No%20Subscription-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/AbdullahAfifyKhalil?frequency=one-time)
[![Monthly Sponsor](https://img.shields.io/badge/Monthly%20Sponsor-GitHub%20Sponsors-db2777?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/AbdullahAfifyKhalil)

## License

MIT. Copyright (c) 2026 Afify by Abdullah Afify. An Afify open-source project. [afify.co/egy-names](https://afify.co/egy-names)
