AI might generate both PHP 7.4 and 8.X code. Or it might generate code that works on your local environment but fails on your remote PHP server.

To prevent this, make it a system instruction for your codebase generations with this prompt:
```
Make sure backward compatible PHP 8.X or PHP 7.4
```