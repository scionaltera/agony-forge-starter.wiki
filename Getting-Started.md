To run Agony Forge for the first time:

1. Make sure you have [Docker](https://www.docker.com/products/docker-desktop) installed.
1. Clone the agony-forge-starter project from GitHub.
1. Open up a terminal, navigate to the project directory and type `docker-compose up`.

You should see it download some containers, then a bunch of logs. When you see a message like `Started AgonyForge in 15.86 seconds` then it's ready to go! Point your web browser at http://localhost:8080 and you'll see the main page.

Try editing some of the files in the starter project. You can make changes to the MUD's website and start overriding the way it looks.

When you're done looking around, you can `Ctrl+C` in your terminal to shut down Agony Forge. To completely delete the Docker containers, type `docker-compose down`.