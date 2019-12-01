GHub now supports running scripts.<br>

To use this feature, create a file (say `script.ghub`) with all the commands you want to run in GHub. Below is a sample script.
```
cd repo BBloggsbott/ghub
clone ~/gitClones
cd user BBloggsbott
ls
```

Now, run the script as `ghub <filename>` (in this case, `ghub script.ghub`). It will execute all the commands line by line.