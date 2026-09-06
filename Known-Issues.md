# Known issues

Open issues that change how you should operate the stack. Check the [tracker](https://github.com/fabriziosalmi/secure-proxy-manager/issues) for the current state; this page is maintained by hand.

## Changing the admin password from the UI may not take effect

[#230](https://github.com/fabriziosalmi/secure-proxy-manager/issues/230), open.

Settings, Change Password, Save. The UI reports the password as updated. It is not: the new password does not work and **the old one still does**.

This one matters more than a usual UI bug, because the failure is silent and points the wrong way. An operator who believes they have rotated the admin credential has not, and has no signal that anything went wrong.

**Until it is fixed**, treat `.env` as the source of truth for the admin credential. Change `BASIC_AUTH_PASSWORD` there and restart the stack:

```bash
docker compose down
# edit BASIC_AUTH_PASSWORD in .env
docker compose up -d
```

Then confirm the old password is actually rejected before considering the rotation done.

## The web container fails to start when something else holds port 80

[#231](https://github.com/fabriziosalmi/secure-proxy-manager/issues/231), open.

If the host already runs a web server, most often nginx, the `web` container cannot bind and fails to start. The surprising part is what happens next: stopping the host service is not enough, because the container stays in its failed state. It needs a forced recreate.

```bash
sudo systemctl stop nginx        # free the port first
docker compose up -d --force-recreate
```

The install script does not currently check whether the ports are free, which is what the issue asks for. If you are installing on a machine that already serves HTTP, check before you start:

```bash
sudo ss -tulpn | grep -E ':(80|443|8443|8011|3128)\b'
```

## The ICAP transport is being replaced

[#143](https://github.com/fabriziosalmi/secure-proxy-manager/issues/143), open.

Squid hands requests to the WAF over ICAP, and that transport currently sits on an abandoned `go-icap` library. Replacing it, with keep-alive, deadlines, preview and streaming, is tracked as phase 2b.

Nothing to do about it as an operator: it is here so that behaviour under load, and the shape of future changes in the WAF path, are not a surprise.
