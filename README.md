# Symfony Blog Project

A simple blog application built with Symfony 7.4 featuring posts and categories management.

## Features

- **Post Management**: Create and list blog posts
- **Category Management**: Organize posts into categories (admin only)
- **PostgreSQL Database**: Robust data persistence with Doctrine ORM
- **Modern Frontend**: Asset Mapper with Stimulus and Turbo (Hotwire)
- **Docker Support**: Containerized PostgreSQL database
- **Security**: Role-based access control for administrative features

## Technology Stack

- **Framework**: Symfony 7.4
- **PHP**: >= 8.2
- **Database**: PostgreSQL 16
- **ORM**: Doctrine ORM 3.6
- **Templating**: Twig
- **Frontend**: 
  - Symfony Asset Mapper
  - Stimulus (Hotwire)
  - Turbo (Hotwire)
- **Testing**: PHPUnit
- **Containerization**: Docker Compose

## Project Structure

```
├── assets/              # Frontend assets (JS, CSS)
├── config/              # Application configuration
├── migrations/          # Doctrine database migrations
├── public/              # Web root directory
├── src/
│   ├── Controller/      # HTTP controllers
│   ├── Entity/          # Doctrine entities
│   ├── Form/            # Symfony form types
│   └── Repository/      # Database repositories
├── templates/           # Twig templates
├── tests/               # PHPUnit tests
└── vendor/              # Composer dependencies
```

## Prerequisites

- PHP 8.2 or higher
- Composer
- Docker and Docker Compose
- Git

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd first_project
```

### 2. Install dependencies

```bash
composer install
```

### 3. Configure environment

Copy the `.env` file and adjust the environment variables:

```bash
cp .env .env.local
```

Edit `.env.local` to configure your database connection if needed.

### 4. Start Docker services

```bash
docker compose up -d
```

This will start a PostgreSQL database container.

### 5. Create the database and run migrations

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
```

### 6. Start the development server

```bash
symfony server:start
```

Or use PHP's built-in server:

```bash
php -S localhost:8000 -t public/
```

The application will be available at `http://localhost:8000`.

## Database Schema

### Post Entity
- `id`: Primary key
- `title`: Post title (max 128 characters)
- `content`: Post content (text)
- `createdAt`: Creation timestamp
- `updatedAt`: Last update timestamp
- `category`: Many-to-one relationship with Category

### Category Entity
- `id`: Primary key
- `name`: Category name (max 128 characters)
- `content`: Category description (text)
- `createdAt`: Creation timestamp
- `updatedAt`: Last update timestamp
- `posts`: One-to-many relationship with Post

## Available Routes

- `GET /post` - List all posts
- `GET /post/new` - Create a new post
- `GET /category` - List all categories (requires ROLE_ADMIN)
- `GET /category/new` - Create a new category (requires ROLE_ADMIN)

## Security

The Category management routes are protected and require `ROLE_ADMIN` access. Configure user roles in your security settings.

## Development

### Run migrations

Create a new migration:

```bash
php bin/console make:migration
```

Execute migrations:

```bash
php bin/console doctrine:migrations:migrate
```

### Asset Management

The project uses Symfony Asset Mapper for managing frontend assets. Assets are located in the `assets/` directory.

To compile assets:

```bash
php bin/console asset-map:compile
```

### Running Tests

```bash
php bin/phpunit
```

Or use the vendor binary:

```bash
vendor/bin/phpunit
```

## Docker Services

The project includes a PostgreSQL database service configured in `compose.yaml`:

- **Service**: PostgreSQL 16 Alpine
- **Default Database**: app
- **Default User**: app
- **Default Password**: !ChangeMe! (change in production!)
- **Port**: 5432 (mapped to host)

### Docker Commands

Start services:
```bash
docker compose up -d
```

Stop services:
```bash
docker compose down
```

View logs:
```bash
docker compose logs -f
```

## Console Commands

Symfony provides many useful console commands:

```bash
# List all available commands
php bin/console list

# Clear cache
php bin/console cache:clear

# Debug routes
php bin/console debug:router

# Create a new entity
php bin/console make:entity
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

Proprietary

## Support

For issues and questions, please open an issue in the repository.
