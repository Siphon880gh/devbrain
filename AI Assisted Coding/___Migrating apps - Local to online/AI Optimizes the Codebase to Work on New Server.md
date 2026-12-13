
Requirements:
- IF VPS: You'll need [[_RECOMMENDED SETUP - Alias passwordless authentication SSH into VPS or Dedicated Server]]

Prompt
- If it's not full stack, then adjust it, eg. "full stack" - "backend"
- Adjust your local environment and remote server so that you can continue developing locally but yet it runs on the online server. 
- You can loosen the local environment if you're okay with using any tech stack or build chain when developing locally, eg. Replace "local MAMP" -> "local environment"
- Adjust remote server appropriately in the prompt
- If you already had a working setup that could work with this new server—like a known port that a process manager like Supervisor keeps alive—you can include those details in your prompt either as a baseline or target. If you want it as a baseline, you can give the AI permission to adapt or suggest better build, run, and deployment architecture that fits the current server.
```
We want to make this full stack app run again, on local MAMP and on Linux server at Hostinger (the SSH command to login is at the ~/.zprofile alias "wi"). We may need to simplify a lot of the architecture so building it, starting it, or running it is optimized for our environments. You can even simplify the MVC and change the tech stack. You can also change the server's settings, configs, dependencies, etc. Analyze and plan out epics/milestones to do so. Do not change code or server yet.
```

It will build out the epics and milestones to adapt your codebase to the online server.

You want it to be a plan first because this keeps the context focused. If there starts to be line changes, the context might dilute and increase the chance for errors.

It might ask you if it's okay to proceed to the next Epic/Milestone or R0, R1, etc. Go through it. You can review the plans or choose not to.

Then the next phase, you ask if the plans are ready, then you tell it to make the improvements now so we can deploy.

---

## Testing and Fixing Deployment

Now you visit the URL and see if the app loads, if it doesn't load, you can prompt:
```
how to test it? when I visit __URL__ it shows __Error_Etc__
```

AI will make further changes. One of the most common problems here is database. It could guide on Mongo for example:
1. AI says: The server's `.env` still has an empty `MONGO_URI`, so the deploy stopped before starting the services and before switching nginx.
2. You say: Please create a .sh file and upload it that will guide me on entering Mongo credentials and other needed information, then we can run the .sh file to get our database setup properly.
3. You then run `./__generated_shell_file_.sh` (whatever AI names it) at the SSH terminal, answer its questions, then tell AI you're done or report to AI any errors.

---

## Change into a thread that changes code and deploys

Once you're done setting up, the chat thread has all the context of how to connect to your code, connect to your ssh, your server's architecture, how to deploy, etc, plus more (especially if some errors had to be ironed out). We can spawn a new chat thread with the relevant context so in the future you can continue making code changes and deploying!

Prompt:
```
This thread is getting too long. Let's create a new thread with context on how to connect to my code, connect to my ssh, and the architecture on the server, so we can continue making changes
```

![[Pasted image 20261211033025.png]]