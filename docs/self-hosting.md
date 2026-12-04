# Connect to your own server

If you already run the POMUNO SQLite backend, keep it on the server’s loopback interface. Forward the configured port over SSH. For a backend listening on port 4319, use this command with your server account and hostname.

```sh
ssh -N -L 4319:127.0.0.1:4319 user@your-server
```

Keep the tunnel open. In POMUNO, open **Settings → Data & backend** and connect to `http://127.0.0.1:4319`. The app opens the database served by that backend. Switching backends does not migrate your local data.

In **Agent**, open the advanced connection settings and enter the SSH host to generate the command for your agent. [Agent connection guide](https://www.nextstepcrm.com/docs#connect)

## Shared web deployment on Vercel and Supabase

A shared browser workspace uses invited accounts and workspace-scoped agent credentials. For server setup or hosted access, use the contact details on the [POMUNO hosting page](https://www.nextstepcrm.com/pricing).
