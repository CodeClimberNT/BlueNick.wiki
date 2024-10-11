# Windows Solution

locate the Python Launcher folder
> Usually at `C:\Users\[USERNAME]\AppData\Local\Programs\Python\Launcher`

Inside you should see a `py.exe` and a `pyw.exe`

Create two additional files named `py.ini` and `pyw.ini`, so that in that folder you should have something like:
* `py.exe`
* `py.ini`
* `pyw.exe`
* `pyw.ini`

> There could be a `*.dll` file, the real important files are the `*.ini` that match with the `*.exe` ones

Now both for `py.ini` and `pyw.ini` paste the following lines:
```toml
[defaults]
python=3.12
```
> 3.12 is the preferred python version you'd like to use

> There could be a better solution modifying some system variable but I'm not sure

[source](https://stackoverflow.com/questions/68121982/multiple-python-versions-installed-how-to-set-the-default-version-for-py-exe)
