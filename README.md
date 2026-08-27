# 📝 Django Blog Platform

A full-featured blog application built with **Django** and **PostgreSQL**, featuring advanced content management, user comments, email sharing, RSS feeds, sitemaps, SEO-friendly URLs, custom template tags, and PostgreSQL-powered full-text search.

This project was built as a hands-on implementation of advanced Django concepts, with a focus on building a structured, maintainable, and production-oriented web application.

---

## 🚀 Features

### 📰 Blog & Content Management

* Create and manage blog posts
* Post detail pages with SEO-friendly slugs
* Tags and categorized content
* Pagination for post listings
* Canonical URLs

### 💬 Comments

* Comment submission forms
* Custom form validation
* Comment management through Django Admin

### 📧 Share Posts by Email

* Share individual blog posts via email
* Dedicated share-by-email form
* Server-side form validation

### 🔍 Advanced Search

The application uses **PostgreSQL full-text search** for efficient content discovery.

Implemented with:

* `SearchVector`
* `SearchRank`
* PostgreSQL trigram similarity

This provides more advanced search capabilities than basic keyword filtering.

> ⚠️ PostgreSQL is required for the full-text search functionality.

### 🏷️ Custom Template Tags & Filters

The project includes custom Django template functionality through:

```text
blog/templatetags/blog_tags.py
```

This demonstrates how to extend Django's template language with reusable:

* Custom template tags
* Custom template filters

### 📡 RSS Feed

The application provides an RSS feed using Django's syndication framework.

Feed URL:

```text
/blog/feed/
```

### 🗺️ Sitemap

A dynamically generated sitemap is provided using Django's sitemap framework.

This helps search engines discover and index blog content.

### ⚙️ Django Admin

The default Django administration interface has been customized to provide improved post and comment management.

---

## 🛠️ Technology Stack

| Technology                  | Purpose                   |
| --------------------------- | ------------------------- |
| Python                      | Core programming language |
| Django                      | Web framework             |
| PostgreSQL                  | Relational database       |
| Django ORM                  | Database interaction      |
| Django Templates            | Server-side rendering     |
| HTML5                       | Frontend structure        |
| CSS3                        | Styling                   |
| RSS                         | Content syndication       |
| PostgreSQL Full-Text Search | Advanced search           |
| Git / GitHub                | Version control           |

---

## 📁 Project Structure

```text
mysite/
│
├── blog/
│   ├── migrations/
│   │
│   ├── templatetags/
│   │   └── blog_tags.py       # Custom template tags & filters
│   │
│   ├── admin.py               # Customized admin site
│   ├── feeds.py               # RSS feed
│   ├── forms.py               # Share-by-email & comment forms
│   ├── models.py              # Post & Comment models
│   ├── sitemaps.py            # Sitemap configuration
│   ├── urls.py                # App URL patterns
│   └── views.py               # Function-based & class-based views
│
├── mysite/
│   ├── settings.py            # Project configuration
│   ├── urls.py                # Root URL configuration
│   └── wsgi.py                # WSGI configuration
│
├── templates/
│   └── blog/                  # Blog templates
│
├── manage.py
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/mysite.git
cd mysite
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the virtual environment on Windows:

```bash
venv\Scripts\activate
```

On macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🐘 PostgreSQL Configuration

Create a PostgreSQL database for the project.

Then configure the database connection in:

```text
mysite/settings.py
```

Example configuration:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "your_database_name",
        "USER": "your_database_user",
        "PASSWORD": "your_database_password",
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```

> 🔐 For production, database credentials should be stored in environment variables rather than committed to GitHub.

### Why PostgreSQL?

PostgreSQL is required for the project's advanced search functionality, including:

* `SearchVector`
* `SearchRank`
* Trigram similarity

---

## 🗄️ Apply Migrations

Run the database migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Create an administrator account:

```bash
python manage.py createsuperuser
```

---

## ▶️ Run the Development Server

Start the Django development server:

```bash
python manage.py runserver
```

Open the application at:

```text
http://127.0.0.1:8000/
```

---

## 🔗 URLs to Explore

| URL                     | Description                    |
| ----------------------- | ------------------------------ |
| `/admin/`               | Django administration site     |
| `/blog/`                | Paginated blog post list       |
| `/blog/<slug>/`         | Post detail with canonical URL |
| `/blog/<slug>/share/`   | Share a post by email          |
| `/blog/<slug>/comment/` | Add a comment                  |
| `/blog/tag/<slug>/`     | Posts filtered by tag          |
| `/blog/feed/`           | RSS feed                       |
| `/blog/sitemap.xml`     | XML sitemap                    |
| `/blog/search/`         | PostgreSQL full-text search    |

---

## 🧠 Key Django Concepts Practiced

### Django ORM

The project uses Django's ORM for:

* Model relationships
* QuerySets
* Custom managers
* Aggregations
* Annotations
* Database filtering and ordering

### Models & Model Forms

Custom models are used for:

* Blog posts
* Comments

Forms include custom validation logic for user-submitted content.

### Function-Based & Class-Based Views

The project demonstrates both:

* Function-Based Views (FBVs)
* Class-Based Views (CBVs)
* Django mixins

This provides practical experience with different Django view architectures.

### Custom Template Tags & Filters

The project extends Django's template system with custom tags and filters.

Example location:

```text
blog/templatetags/blog_tags.py
```

### Django Contrib Applications

The project uses several Django contrib components, including:

* `django.contrib.admin`
* `django.contrib.sitemaps`
* `django.contrib.syndication`
* `django.contrib.postgres`

### SEO

The application implements several SEO-related practices:

* SEO-friendly slugs
* Canonical URLs
* XML sitemap
* RSS feed
* Structured content URLs

---

## 🔎 PostgreSQL Search

The search functionality uses PostgreSQL's advanced search capabilities.

### Full-Text Search

The application uses:

```python
SearchVector
SearchRank
```

to search and rank blog content based on relevance.

### Trigram Similarity

PostgreSQL trigram similarity is used to improve matching for search terms that are not exact matches.

This provides a more flexible search experience than basic Django `icontains` queries.

---

## 📚 What This Project Demonstrates

This project demonstrates practical experience with:

* Django application architecture
* Django ORM
* QuerySets
* Custom model managers
* Aggregations
* Annotations
* Model Forms
* Custom form validation
* Function-Based Views
* Class-Based Views
* Django mixins
* Custom template tags
* Custom template filters
* Django Admin customization
* PostgreSQL
* Full-text search
* Search ranking
* Trigram similarity
* RSS feeds
* XML sitemaps
* Canonical URLs
* SEO fundamentals
* Pagination
* Git and GitHub

---

## 🎯 Learning Objectives

The primary objective of this project was to gain practical experience building a feature-rich Django application while understanding how Django's core components work together.

Key areas of focus included:

1. Designing Django models and database queries
2. Building reusable views and forms
3. Extending the Django template system
4. Implementing PostgreSQL-powered search
5. Adding RSS and sitemap functionality
6. Applying basic SEO principles
7. Customizing Django's administration interface

---

## 📸 Screenshots

Add screenshots of the application here:

```text
docs/
├── blog-home.png
├── post-detail.png
├── search.png
├── admin.png
└── comments.png
```

Example:

```markdown
![Blog Homepage](docs/blog-home.png)
```

---

## 🔮 Future Improvements

Potential improvements include:

* [ ] User authentication and profiles
* [ ] User dashboard
* [ ] Post creation from the frontend
* [ ] Markdown editor
* [ ] REST API with Django REST Framework
* [ ] Automated tests
* [ ] Docker support
* [ ] Production deployment configuration
* [ ] PostgreSQL performance optimization
* [ ] Image optimization
* [ ] Email verification
* [ ] Social sharing integrations

---

## 📄 License

This project is intended primarily for educational and portfolio purposes.

If this project is based on material from a course, book, or tutorial, please review the original project's licensing terms before redistributing or relicensing the code.

