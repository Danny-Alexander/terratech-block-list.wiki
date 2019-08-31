There's a script in `test` folder to host the repo folder using a basic python web server for windows. It should be trivial to execute the same python command on other OS's though I don't know how exactly.

## Windows

1. [Install Python 3](https://www.python.org/downloads/) if it's not already installed
1. Run `start-web-server.cmd` script in the `test` folder <details><summary>Expected result</summary>A console window opens with ``` Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ... ``` or similar.</details>
1. Open http://localhost:8000 in your browser

### Trouble shooting

- Problem opening the port (something's already using it): edit the script and change 8000 to something else

- `py` is not recognised: Either
  - Replace `py` with quoted path to python 3 executable in the script

  - Re-install python and select to add `py` to your path (or something like that)

## Other OS's

You should be able to run the same python command to start the web server and serve the repository folder. You could ask in TerraTech discord if you run into trouble.
