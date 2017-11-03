## Setting up local development environment

```sh
cd [your projects directory]
git clone git@github.com:OndraM/selenium-workshop-phpce
cd selenium-workshop-phpce
git checkout step-0
composer install
```

### Start docker
```sh
docker run -p 4444:4444 -p 5900:5900 selenium/standalone-chrome-debug:3.6.0
```

```sh
vncviewer 127.0.0.1:5900 # on Linux
open vnc://127.0.0.1:5900 # on Mac

```

### Or start selenium locally
See [README](https://github.com/OndraM/selenium-workshop-phpce#b-classic-setup-only-steps-). 

## Steward help
```sh
vendor/bin/steward run --help
```
## Start tests via Steward
```sh
vendor/bin/steward run staging chrome -vvv
```

## Implementing first basic test
https://phpce-gz65nia-mxk4rjvb4la6e.eu.platform.sh/ 

**Test scenario:**
"Product detail loads basic product information"

1. Open product detail page
2. Check product header is as expected
3. Check product price is as expected


### `⇒ git checkout step-1` - basic test (without Page Object)
### `⇒ git checkout step-1-fixed` - previous test refactored to use Page Objects

## Finding elements
### Steward simplified syntax  (syntax sugar)

```php
$element = $this->findByCss('.foo');
$element = $this->findByXpath('//table/tr/td[2]//a');
$elements = $this->findMultipleByCss('.foo');
```

### Other methods
`findByClass`, `findById`, `findByName`, `findByLinkText`, `findByPartialLinkText`, `findByTag`

### Traditional php-webdriver way
```php
$element = $this->wd->findElement(WebDriverBy::cssSelector('.foo'));
```

## Extending Page Objects
### `⇒ git checkout step-2` - using multiple Page Objects etc.

## Extending Page Objects II.

`git checkout -f step-3`

https://phpce-gz65nia-mxk4rjvb4la6e.eu.platform.sh/ 

**Test scenario:**
"Multiple products could be added to a cart"

1. Open product A detail page
2. Add product A to cart
3. Cart listing is opened
4. __Open product B detail page__ (hint: just add slug)
5. __Add product B to cart__
6. __Cart listing is opened__ (hint: `addToCart()` method returns `CartPage`)
7. __Cart contain two products__ - A and B (hint: finish `getNamesOfProductsInCart()` method of `CartPage`) 

### `⇒ git checkout step-3-fixed`
