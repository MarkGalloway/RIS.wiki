1. Install [PyCharm](https://www.jetbrains.com/pycharm/) Professional Edition (30-day trial, has support for the tools we're using).
1. When it starts, choose `open directory` and select the RIS install directory. Let PyCharm index the files.
1. Add the virtualenv we already set up for the project like [this](https://www.jetbrains.com/pycharm/help/adding-existing-virtual-environment.html).
1. Under `Run > Edit Configurations...` select `run.py` for the Script.
1. Click the run button. You should see something like the following appear in the console.

    ```
/Users/colinhunt/env/RIS/bin/python3.4 /Users/colinhunt/projects/RIS/run.py
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
 * Restarting with stat
```
1. Check that the app works by navigating to `http://127.0.0.1:5000/` and verifying that you see the homepage.