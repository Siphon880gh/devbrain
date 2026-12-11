This will make it easy for your AI Agent to take care of server operations and even deploy online for you.

Requirements:
You have SSH passwordless aka SSH key authentication setup already. You know it's been setup because you can login to your SSH using:
```
ssh -i ~/.ssh/PRIVATE_KEY -p 22 ROOT_USER@X.XX.XXX.XXX -tt "cd /home/wengindustries/htdocs/wengindustries.com && bash --login"
```

Make sure to have an alias that runs that long command so it's convenient for you to pass it to the AI Agent in the future (dont have to remember the SSH key file path):
1. At `~/.zprofile` add an alias, for example, mines is "wi" for "wengindustries" which when I type `wi` into the command line lets me SSH into my wengindustries.com:
```
alias wi='ssh -i ~/.ssh/PRIVATE_KEY -p 22 ROOT_USER@X.XX.XXX.XXX -tt "cd /home/wengindustries/htdocs/wengindustries.com && bash --login"
```

Then you can prompt things like:
```
I grant you access to logging into my ssh. Use the command `wi` that is saved at ~/.zprofile. We are uploading FILES.zip to my web root for wengindustries.com
```

Or:
```
Please deploy to app/APP1 by logging into SSH. The command to do so is saved at ~/.zprofile as `wi`. Test the app at https://wengindustries.com/APP1. If it fails to load, please look at if it's a an issue of building, dependencies, configuration, etc at the server and try to fix it.
```