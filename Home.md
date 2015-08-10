Welcome to the domspad.github.io wiki!

# Developing

    workon peekpok
    make devserver
In browser, use the prefix `http://127.0.0.1:8000/` to see develop version.
Be sure to comment out `SITEURL` variable in `pelicanconf.py` when developing (then turn back on when pushing new output to git repo), so that links won't take you to the actual website when developing

### in writing a new post : 

    fab make_entry:<title>
then you can `make devserver` and continue to edit and save file to see updated changes

had to remove `# SITEURL = 'http://domspad.github.io/'`, to avoid developing version to link directly to hosted version