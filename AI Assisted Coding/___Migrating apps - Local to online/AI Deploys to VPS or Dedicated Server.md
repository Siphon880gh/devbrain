Requirements:
- [[_RECOMMENDED SETUP - Alias passwordless authentication SSH into VPS or Dedicated Server]]

While your harness is pointing to your codebase or github repo, run this prompt:
- Adjust your app path, profile path, alias, and website url appropriately:
```
Please deploy to app/APP1 by logging into SSH. The command to do so is saved at ~/.zprofile as `wi`. Test the app at https://wengindustries.com/APP1. If it fails to load, please look at if it's a an issue of building, dependencies, configuration, etc at the server and try to fix it.
```