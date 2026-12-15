# Events Management App

An event management web application built with **Symfony**. It lets you manage events, categories, clients, and registrations through a Twig-based interface.

## Features
- Event management (create, view, update, delete)
- Categories for events
- Client management
- Event registrations
- Clean Twig templates with Symfony forms and validation

## Tech Stack
- PHP >= 8.1
- Symfony 6.4
- Doctrine ORM 3 & Doctrine Migrations
- Twig, Symfony Form, Security, Validator
- AssetMapper, Stimulus, Turbo
- Relational database configured via `DATABASE_URL`

## Project Structure
~~~
events/
├── assets/           # Frontend assets
├── config/           # Symfony configuration
├── migrations/       # Doctrine migrations
├── public/           # Web root
├── src/
│   ├── Controller/   # ClientController, EventController
│   ├── Entity/       # Categorie, Client, Event, Inscription
│   ├── Form/         # Symfony forms
│   └── Repository/   # Doctrine repositories
├── templates/        # Twig views (client/, event/, base.html.twig)
└── tests/            # Automated tests
~~~

## Getting Started

### Prerequisites
- PHP 8.1+ with required extensions
- Composer
- A supported database server (e.g. MySQL/MariaDB)

### Installation
~~~bash
composer install
~~~

Configure your database connection in `.env.local` (see `.env` for available variables).

~~~bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
symfony server:start
~~~

Alternatively, serve the `public/` directory with any PHP web server.

## Author
**Amir El Ouni (AMIROUNI)** — [GitHub](https://github.com/AMIROUNI)
