# 3Depot

A web app for uploading, viewing and sharing 3D models in the browser.

## Features
- Account registration and login
- Upload `.glb` models with a name, description and category
- A personal depot of your own models and a shared feed
- Interactive 3D viewing

## Built with
Python, Flask, Jinja, SQLite, HTML, CSS, JavaScript and Google's model-viewer. The app uses the CS50 library and was developed in the CS50 codespace.

## Run it
```bash
cd 3Depot
pip install flask flask-session cs50 werkzeug boto3
flask run
```

More detail: [design notes](3Depot/DESIGN.md) · [demo video](https://www.youtube.com/watch?v=67LJnXjonX8)
