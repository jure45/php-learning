# php-learning

My notes and progress while learning PHP from scratch. This repo is a small
demo site I build up lecture by lecture. The README is a running log — every
time I finish more lectures I update it.

Last updated: 2026-12-29

---

## Running the project

The site runs in Docker (PHP 8.4 CLI + MySQL 8.4):

```bash
docker compose up
```

Then open http://localhost:8000

The `app` container serves the project with the built-in dev server
(`php -S 0.0.0.0:8000`), with the project folder mounted at `/app`.
The `db` container runs MySQL (root password: `secret`) and creates a database
called `myapp` on first start. Its data lives in a named Docker volume so it
survives restarts. `depends_on` makes Docker start `db` before `app`.

Inside Docker, PHP reaches MySQL by the **service name** `db` as the host
name, not `localhost`.

## Project structure

```
index.php             # front controller — the single entry point
config.php            # settings (database host, port, name, charset)
Database.php          # Database class that wraps PDO
router.php            # URI -> controller mapping + abort()
function.php           # small helpers (dd, urlIs)
controllers/          # one file per page, sets data then loads a view
  index.php
  about.php
  contact.php
view/                 # the HTML templates
  index.view.php
  about.view.php
  contact.view.php
  404.php
  partials/           # pieces shared between views
    head.php
    nav.php
    banner.php
    footer.php
DockerFile            # PHP 8.4 image + pdo_mysql extension
docker-compose.yaml   # app (php) + db (mysql) services
```

---

## What I have learned / done so far

### 1. PHP basics and echoing to the page
- Writing PHP inside `.php` files with `<?php ... ?>`, and the short echo
  syntax `<?= $variable ?>` for printing a value inside HTML.
- Using variables to pass data from PHP into the markup (for example
  `$heading`, which each controller sets and the banner partial prints).

### 2. Separating logic from markup
Instead of mixing everything in one file, each page is split in two:
- a **controller** (`controllers/about.php`) that prepares the data,
- a **view** (`view/about.view.php`) that only contains HTML.

The controller sets `$heading` and then `require`s its view. The view can use
`$heading` because `require` pulls the file in at that point, so it shares the
same variable scope.

### 3. Partials — not repeating myself
The parts that are the same on every page live in `view/partials/`:
- `head.php` — doctype, `<head>`, Tailwind CDN script, opening `<body>`
- `nav.php` — the top navigation bar
- `banner.php` — the page title block that prints `$heading`
- `footer.php` — closing tags

Every view just requires these, so changing the nav once changes it everywhere.

### 4. A front controller + router
All requests go through `index.php`, which loads the helpers and the router.
`router.php` does the real work:

```php
$uri = parse_url($_SERVER['REQUEST_URI'])['path'];

$routes = [
    '/'        => 'controllers/index.php',
    '/about'   => 'controllers/about.php',
    '/contact' => 'controllers/contact.php',
];
```

Things I picked up here:
- `$_SERVER['REQUEST_URI']` gives the requested path — and `parse_url(...)['path']`
  strips off any query string so `/about?x=1` still matches `/about`.
- An associative array is a clean way to map a URL to a file.
- `array_key_exists()` to check whether a route is defined.

### 5. Handling 404s
When no route matches, `abort()` runs:

```php
function abort($code = 404){
  http_response_code($code);
  require "view/{$code}.php";
  die();
}
```

What this taught me:
- **Default parameter values** (`$code = 404`).
- Sending a real status code with `http_response_code()`, not just showing an
  error page that pretends to be a 200.
- **String interpolation** with `{$code}` inside double quotes.
- `die()` to stop execution so nothing else renders after the error page.

### 6. Helper functions
`function.php` holds small utilities I reuse:
- `dd($value)` — "dump and die": `var_dump` inside a `<pre>` then `die()`.
  My main debugging tool so far.
- `urlIs($value)` — compares `$_SERVER['REQUEST_URI']` with a path, used in
  the nav to highlight the active link.

### 7. Docker for the dev environment
Rather than installing PHP and MySQL on my machine:
- `DockerFile` starts from `php:8.4-cli` and installs the `pdo_mysql`
  extension (so PHP can talk to MySQL with PDO).
- `docker-compose.yaml` defines two services, `php` and `db`, plus a volume
  for the database data.

Concepts learned: images vs containers, `build` vs `image`, port mapping
(`8000:8000`), bind-mounting the source so edits show up instantly, and named
volumes for persistence.

### 8. Styling with Tailwind
The layout uses Tailwind via the CDN script in `head.php`, with markup based
on Tailwind UI components (nav bar, page heading, container widths).

### 9. Connecting to MySQL with PDO
PDO is PHP's built-in way to talk to a database. To connect you give it a
**DSN** (data source name), a username and a password:

```php
$dsn = 'mysql:host=db;port=3306;dbname=myapp;charset=utf8mb4';
$pdo = new PDO($dsn, 'root', 'secret');
```

- `charset=utf8mb4` so all characters (including emoji) are stored correctly.
- `PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC` makes results come back
  as associative arrays (`$post['title']`) instead of having every column
  twice (by name *and* by number).

### 10. My first class — `Database`
Instead of writing the PDO code in `index.php`, I wrapped it in a class in
`Database.php`:

```php
class Database {
    public $conncetion;

    public function __construct($config, $username = 'root', $password = 'secret')
    {
        $dsn = 'mysql:' . http_build_query($config, '', ';');
        $this->conncetion = new PDO($dsn, $username, $password, [
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC
        ]);
    }

    public function query($query, $params = [])
    {
        $statement = $this->conncetion->prepare($query);
        $statement->execute($params);
        return $statement;
    }
}
```

Things I picked up here:
- **Classes and objects**: `class` defines the blueprint, `new Database(...)`
  creates an object from it.
- **Properties** (`public $conncetion`) store data on the object, and
  **methods** (`query()`) are functions that belong to it.
- The **constructor** `__construct()` runs automatically when the object is
  created — a good place to open the connection once.
- `$this` means "this object", and `->` accesses its properties and methods.
- `http_build_query($config, '', ';')` turns the config array into
  `host=db;port=3306;dbname=myapp;charset=utf8mb4`, so the DSN is built from
  the array instead of typed by hand.
- `query()` returns the statement, so I can **chain** calls:
  `$db->query(...)->fetch()` for one row or `->fetchAll()` for all rows.

### 11. A config file
`config.php` doesn't echo anything — it just `return`s an array:

```php
return [
    'database' => [
        'host'    => 'db',
        'port'    => '3306',
        'dbname'  => 'myapp',
        'charset' => 'utf8mb4',
    ],
];
```

and `index.php` picks it up with `$config = require 'config.php';`.
Lesson: `require` can **return a value**, which keeps settings in one place,
separate from the code that uses them.

### 12. Prepared statements and SQL injection
In `index.php` I read an id from the URL (`/?id=1`) and look up a post:

```php
$id = $_GET['id'] ?? null;
$query = "select * from posts where id = :id";

$posts = $db->query($query, [':id' => $id])->fetch();
```

What this taught me:
- `$_GET` holds the query-string values from the URL.
- The **null coalescing operator** `??` gives a fallback (`null`) when the key
  doesn't exist, instead of a warning.
- **Never** put user input straight into SQL like
  `"... where id = {$_GET['id']}"` — someone could type SQL into the URL
  (**SQL injection**).
- Instead use a **placeholder** (`:id`) in the query, `prepare()` it, and pass
  the real value separately to `execute()`. PDO keeps the value as data, so it
  can never change the query itself.

---

## Where I am right now

Working: routing, the three pages, shared partials, the 404 page, the
Docker setup, and a database connection through the `Database` class with
prepared statements.

In progress / next up:
- `index.php` is currently a test page for the database: `require 'router.php'`
  is commented out and it just `dd()`s the post it finds. Once the database
  part is done, the router goes back in and the queries move into the
  controllers.
- The `posts` table has to exist in the `myapp` database (with an `id`
  column) for the query to return something.

Known issues I still need to fix:
- The active-link highlighting in `view/partials/nav.php` has a broken
  ternary — the `?` is inside the `urlIs()` call:
  `urlIs('/' ?' bg-gray-900 text-white' : 'text-white-300')` instead of
  `urlIs('/') ? ' bg-gray-900 text-white' : 'text-white-300'`.
- The `require` paths in the views are inconsistent — some are relative to the
  view folder (`partials/head.php`) and some relative to the project root
  (`view/partials/nav.php`).
- Typos in the page copy ("Hello wlcome", "was not founde").
- `DockerFile` should be spelled `Dockerfile`.
- `$conncetion` in `Database.php` should be spelled `$connection`.
- The username and password are default values in the `Database`
  constructor; they would fit better in `config.php`.

---

## Lecture log

| Date | What I covered |
|------|----------------|
| 2026-12-15 | First files: `function.php` with `dd()` and `urlIs()` |
| 2026-12-16 | Controllers split out into `controllers/` |
| 2026-12-17 | Router, `abort()`/404 page, Docker + docker-compose setup |
| 2026-12-19 | Front controller `index.php` tidied up, MySQL next |
| 2026-12-29 | PDO connection, `Database` class, `config.php`, prepared statements, `??` operator; Docker service renamed to `app` with `depends_on` |
