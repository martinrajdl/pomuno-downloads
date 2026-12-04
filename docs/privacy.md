# Privacy

The Mac app stores your knowledge base and records in your selected SQLite database. You can keep that file on your Mac or use a private backend. Your agent provider can process the workspace information it reads. Choosing a hosted workspace uses its configured Vercel service, Supabase database and Apple sign-in. Only invited members and authorized agent connections can access that workspace.

## Optional usage counts

**Settings → Privacy → Share anonymous usage** is off by default. If you turn it on, the packaged app sends up to one successful check-in per UTC day while its window is focused. A check-in contains the payload format version, UTC date, a rotating daily identifier, app version and operating system family. The seed used to generate the daily identifier stays on your computer. Check-ins exclude records, notes, prompts and database paths.

Receipts are stored privately in Vercel Blob in Frankfurt and are scheduled for deletion after 31 days. Service outages or quotas can delay cleanup. Vercel processes ordinary network metadata, including IP addresses. The application does not store those addresses in usage receipts. Turning the setting off stops future check-ins and removes the seed.

## Update checks

The packaged Mac app checks Electron’s update service at startup and every six hours. The request includes the app version and CPU architecture. You can turn off automatic checks under **Settings → App updates** and still check manually.

POMUNO 0.6.0 and earlier point to the retired download address. To update these versions, download the signed ZIP from the [release page](https://github.com/martinrajdl/pomuno-downloads/releases/latest).

On a supported release, choosing **Download update** retrieves a signed archive from GitHub. Electron and GitHub receive the network information needed to serve those requests. GitHub also counts downloads of each release file.
