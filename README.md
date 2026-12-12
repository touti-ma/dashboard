<!-- dashboard-banner:start (kept up to date by the builds) -->
<p align="center">
  <a href="https://touti-ma.github.io/dashboard/"><img src="https://touti-ma.github.io/dashboard/banner.svg" alt="Open the dashboard" width="640"></a><br>
  <a href="https://touti-ma.github.io/dashboard/"><b>https://touti-ma.github.io/dashboard/</b></a>
</p>
<!-- dashboard-banner:end -->

# Dashboard starter

Template for your own **GitHub dashboard**: a static site, hosted for free on GitHub Pages, about any public
repository, profile or group of repositories (several repositories, or a whole organization). It is built by [Dashboard-maker](https://github.com/SalimMc/Dashboard-maker); this
repository only holds the two workflows that call it and, once configured, your configuration (`dashboard-configs/`).

## Set up (5 minutes)

1. Click **Use this template → Create a new repository**. Keep it **public**.
2. In your new repository: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. **Actions → Build dashboard → Run workflow**. When it is done, open the address it shows
   (`https://<you>.github.io/<repository>/`): it is the setup page.
4. Paste the link of a repository, a profile or organization, or several repository links, click **Analyze**, choose what to show, then click
   **Save on GitHub** and **Commit changes**.

That commit builds your dashboard (2 to 5 minutes). It then rebuilds every 2 hours by itself.
The first build also puts a banner with the link of the site at the top of this README.

## What is in here

| File | Role |
|---|---|
| `.github/workflows/dashboard.yml` | builds the dashboard with the engine and deploys it to Pages |
| `.github/workflows/refresh.yml` | rebuilds it every 2 hours |
| `dashboard-configs/` | what to show: one file per saved configuration, the newest is used; created by the setup page |
| `data` branch | created by the builds: `history.json`, one snapshot per day for the Trends tab, and the achievements |

You never need to update anything: the workflows use `@v1`, which always points to the latest v1 release
of the engine.

## Change the configuration

Open the settings (the gear at the top right of your dashboard) and click **Reconfigure**: the setup page opens with your current choices. Change
what you want (sections, repositories, title, weeks or months…), click **Save on GitHub**, then **Commit changes**:
the file is already filled in, nothing to copy.
Reference: [configuration](https://github.com/SalimMc/Dashboard-maker/blob/main/docs/configuration.md) ·
[sections](https://github.com/SalimMc/Dashboard-maker/blob/main/docs/sections.md) ·
[troubleshooting](https://github.com/SalimMc/Dashboard-maker/blob/main/docs/getting-started.md#troubleshooting).
