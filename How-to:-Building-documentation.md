# How to: build documentation for a new or existing release

* Check out the tag or commit for the relevant release, and make sure your local clone is clean:

  ```
  traits$ git checkout 6.0.0
  traits$ git clean -ffxd
  ```

* Build the development environment:

  ```
  traits$ python etstool.py install
  ```

* Build the documentation:
  ```
  traits$ python etstool.py docs
  ```
  You should see lots of output ending with something like this:
  ```
  build succeeded.

  The HTML pages are in build/html.
  ```

* Test the built documentation locally. If you try to view the files directly in a browser (with the `file://` protocol), you may run into CSRF warnings. Instead, you can set up a local server:

  ```
  traits$ cd docs/build/html/
  traits$ python -m http.server
  Serving HTTP on :: port 8000 (http://[::]:8000/) ...
  ```
  Now navigate to `http://localhost:8000/` in a browser window to browse the documentation. If you can, it's worth turning on JavaScript console warnings while you browse. Once you're happy, do a Ctrl-C to quit the server process.
  ```
  ^C
  Keyboard interrupt received, exiting.
  mirzakhani:html mdickinson$ cd ../../..
  ```

  