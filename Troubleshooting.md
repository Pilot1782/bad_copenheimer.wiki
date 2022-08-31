# Common Errors

`Failed to import _______`
`No module named _____`


### Usual fix

run `python3.x -n pip install {failed package}`

-----

`No such file or directory ______`

### Usual fix

Make sure the paths defined in `.env` and `settings.json` are correct.
Make sure if you are running this from a terminal that the terminal is in the correct directory or that the supplied directory is correct.

-----

```
Unclosed Client Session
...
```

### Usual Fix

This shows when the given path is incorrect or when the bot token is left as default or an incorrect value.