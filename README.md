# 🎬 Movie Database Management System

A command-line movie search application written in **C** using **SQLite**. Search movies by title or director, and view details such as runtime, revenue, release date and overview.

## 🚀 Features

- Search movies by full or partial title (case-insensitive)
- Search movies by director
- Director summary: total movies, average runtime and top-revenue movie
- View a movie's overview by its ID

## 📂 Files

| File | Description |
|---|---|
| `movies.c` | Basic version: search movie titles |
| `movieoverview.c` | Title search, plus full details when the title matches exactly |
| `movietable.c` | Full version: title and director search, results table and overview by ID |
| `passwordcode.c` | Separate practice program: a password-protected phonebook that saves contacts to a text file |

## 🛠️ Requirements

- GCC
- SQLite3 development library

On Debian or Ubuntu:

```bash
sudo apt install gcc libsqlite3-dev
```

## ⚙️ Build and Run

```bash
git clone https://github.com/lokesh1725/movie.git
cd movie
gcc movietable.c -o movietable -lsqlite3
./movietable
```

### Database

The programs read a SQLite database named `movies.db` from the current folder. It is not included in this repository, so you need to provide your own with these tables:

| Table | Columns used |
|---|---|
| `movie` | `movie_id`, `title`, `runtime`, `revenue`, `release_date`, `overview` |
| `movie_crew` | `movie_id`, `person_id`, `job` |
| `person` | `person_id`, `person_name` |

## 📸 Screenshots

### Movie search

![Movie search](movies.png)

### Movie details

![Movie details](movieoverview.png)

### Table view

![Table view 1](movietable1.png)

![Table view 2](movietable2.png)

## 👨‍💻 Author

**Lokeshwaran K** - [@lokesh1725](https://github.com/lokesh1725)
