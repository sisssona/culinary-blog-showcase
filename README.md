# Panitsa – a culinary community platform (showcase)

A full-stack recipe community and small online shop: people share recipes, comment, rate and follow cooks; admins moderate content and manage the shop. The site is bilingual (Bulgarian / English).

> **About this repository.** This is a showcase: the source code is in a private repository, and I am happy to walk through it or give access on request.
> **How it was built:** the project was developed with AI coding assistants (including Claude). I defined the product, directed the work, ran and tested it, and iterate on it continuously. I am still learning web development and am being open about that.

## What it does

- **Recipes** – community recipes with categories, tags, ingredient and step lists, photos and videos, search and filters, and ingredient scaling by servings.
- **Community** – comments with replies, likes, favourites, ratings, "I cooked it" photo results, following cooks.
- **Moderation** – content reports (also from visitors without an account), moderation queue, notification emails with the reason, audit log of admin actions.
- **Encyclopedia** – articles about cooking and ingredients.
- **Shop** – physical and digital products, cart, orders, tokenised download links for digital goods, right-of-withdrawal flow.
- **Shopping list** – adds recipe ingredients and sums up quantities.
- **Newsletter** – double opt-in by email, unsubscribe link.
- **Accounts** – registration with email confirmation, password reset, Google sign-in, JWT authentication, roles (user / admin).
- **Bilingual** – full UI in Bulgarian and English; recipes keep their original language and are translated in the background.
- **Media pipeline** – uploaded images are converted to WebP with thumbnails; video processing with ffmpeg.
- **Safety & legal** – rate limiting, upload size and type limits, recorded acceptance of terms, minimum age check, privacy and cookie pages.

## Tech stack

| Layer | Technologies |
|---|---|
| Backend | .NET 8, ASP.NET Core Web API, Entity Framework Core 8, PostgreSQL (Npgsql), JWT, BCrypt, MailKit (SMTP), Magick.NET |
| Frontend | React 19, Vite, React Router 7, Axios, i18next |
| Tests | xUnit, Moq, Testcontainers (real PostgreSQL), `WebApplicationFactory` – about 170 automated tests |
| DevOps | Docker and Docker Compose (nginx + SPA, API, PostgreSQL), GitHub Actions CI |

## Architecture

```
Browser ──► nginx (serves the React SPA, proxies /api and /uploads)
                         │
                         ▼
              ASP.NET Core Web API (16 controllers, /api/v1/*)
              ├─ EF Core + migrations (applied on start)
              ├─ file storage (uploads, private digital products)
              └─ email, translation and audit services
                         │
                         ▼
                    PostgreSQL
```

## Screenshots

Screenshots of the running site (the first two are the Bulgarian UI, the rest the English UI).

| | |
|---|---|
| ![Home page](screenshots/01-home.png) | ![Featured and newest recipes](screenshots/02-featured-recipes.png) |
| **Home page** – search by ingredient or dish, category shortcuts | **Home page** – featured, newest and quick recipes |
| ![Recipe list](screenshots/03-recipe-list.png) | ![Recipe cards](screenshots/04-recipe-cards.png) |
| **Recipe list** – category menu, "what do I have at home?" search, time filters, sorting | **Recipe cards** – photos, tags, difficulty, paging |
| ![Recipe page](screenshots/05-recipe-page.png) | ![Ingredients and steps](screenshots/06-ingredients-and-steps.png) |
| **Recipe page** – photo gallery, times, add to favourites / shopping list, print | **Ingredients and steps** – servings scaling, tick-off list, measure units switch |

The shop section is hidden until the first product is added, so it is not shown here.

## Contact

GitHub: [@sisssona](https://github.com/sisssona)
