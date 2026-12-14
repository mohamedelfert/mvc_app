# MVC App

Creating my own framework using the **MVC pattern** in plain PHP — with an **employees registration system** built on top of it as the sample application.

## What's included

- **Front controller** — `public/index.php` bootstraps and dispatches every request.
- **Custom autoloader**, input filtering, helper functions, and a database layer under `app/lib`.
- **Template engine** — layout parts configured in `app/config`, rendered by the template class.
- **Multi-language support** — language files under `app/languages` with a dedicated language controller.
- **Base classes** — `AbstractController` and `AbstractModel` to extend for new modules.
- **Employees module** — employees controller/model/views for registering and managing employees, plus index and not-found pages.
- **Public assets** — CSS, JS, fonts, and images in `public/` with an `.htaccess` rewrite setup.

## Project structure

```
app/
  config/       configuration and template config
  controllers/  abstract, index, employees, language, not-found
  languages/    translation files
  lib/          front controller, autoloader, template, language,
                input filter, helper, database layer
  models/       abstract model, employees model
  template/     layout templates
  views/        employees, index, not-found views
public/         entry point (index.php) and static assets
```

## Getting started

### Requirements

- PHP with a web server (Apache with `mod_rewrite`, or PHP's built-in server)
- MySQL (for the employees module)

### Installation

```bash
git clone https://github.com/mohamedelfert/mvc_app.git
cd mvc_app
```

Point your web server's document root at the `public/` directory, set your database settings in `app/config`, and open the site in your browser. For a quick local run:

```bash
php -S localhost:8000 -t public
```
