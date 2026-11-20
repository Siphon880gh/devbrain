After you edit an Nginx vhost (server block), **reload**. Do not restart as the default.

## After a vhost edit

```bash
sudo nginx -t && sudo systemctl reload nginx
```

`nginx -t` only validates. Reload is what applies the new vhost. If the test fails, fix the config first. Do not reload or restart a broken config.

## Reload (usual)

Applies the new config without dropping connections. Existing requests finish on the old workers.

On most systemd servers (Debian, Ubuntu, AlmaLinux, Rocky, CentOS-style):

```bash
sudo systemctl reload nginx
```

Without systemd, or inside a container:

```bash
sudo nginx -s reload
```

`-s` sends a signal to the Nginx master process. Here the signal is `reload`.

## Restart (only when reload is not enough)

```bash
sudo systemctl restart nginx
```

This stops Nginx and starts it again. In-flight requests can drop.

Use restart when:

- Nginx will not start
- The Nginx binary or a module changed
- You need a clean process (for example after some OS-level permission or user changes)

Do **not** use restart as the default “I edited a vhost” command.

## Check that it applied

```bash
sudo systemctl status nginx
```

Service events (reload, restart, crash, config errors sent to stderr):

```bash
journalctl -u nginx -f
```

That is not the access/error log. For request logs, see [[Logging - Determining where logging is]].

## Related

- [[Nginx Vhost Common Need - Reload vhost etc]]
- [[Nginx - Compare nginx -t with reload and restart]]
- [[_Configure Site (Nginx Fundamental)]]
- [[Nginx Troubleshooting - Wont Start]]
- [[journalctl - Follow a unit with -u (nginx example)]]
