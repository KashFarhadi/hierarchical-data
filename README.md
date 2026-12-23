# Welcome to Django! Hierarchical Data. Using a Modified Preorder Tree Traversal (MPTT), we can treat all our data like a gigantic tree. In this project, I've created a simple Django server that uses MPTT models from django-mptt to create a Dropbox-esque web interface where you can create "folders" and "files" in an arbitrary structure and then display that structure.

### Completed by
Kash Farhadi

## Run it
Needs Python 3.13 and [Pipenv](https://pipenv.pypa.io/).

```sh
pipenv sync --dev
pipenv run python manage.py migrate
pipenv run python manage.py createsuperuser
pipenv run python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin page: http://127.0.0.1:8000/admin/). For local use only: `DEBUG` is on and the secret key is in the repository.

- `db.sqlite3` is committed with sample data. `migrate` and anything you add are written to that file; `git restore db.sqlite3` undoes it.
- Add files at `/add/`.
