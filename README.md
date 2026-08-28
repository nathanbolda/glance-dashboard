# Glance Dashboard

> A one-page Glance dashboard built around aesthetics, usability, and the things I actually care about.

![Dashboard Screenshot](dashboard.png)

## About

I wanted a dashboard that I would actually enjoy using.

A lot of homelab dashboards focus heavily on server monitoring — CPU usage, RAM, uptime, container health, network statistics, and endless graphs.

That's not really what I wanted.

I'm the kind of person who sets something up and then wants to forget about it. If something breaks, I'll know because something I actually use stops working.

Instead, I wanted a **single-page dashboard** that acts as a personal home screen for the things I use and care about most.

The goal was to keep everything organized, polished, and accessible without filling the screen with information just because it was available.

## What's Included

### 🚀 Quick Access

- ChatGPT
- Gmail
- Google Drive
- Documents
- PDF Editor
- Budget
- Chase
- College
- YouTube
- Reddit
- Facebook
- Google Photos
- Personal services
- Plex and media services
- NAS and server management

### 📰 News & Media

- Reddit feeds
- Trending movies and TV
- Plex activity

### 🏈 Personal

- Chicago Bears schedule
- Calendar
- NAS storage usage
- Internet speed
- Year progress
- Age counter

## Design Philosophy

The biggest constraint I gave myself was:

**Keep it to one page.**

Instead of adding every useful widget I could find, I tried to be intentional about what actually deserved a place on the home screen.

If I wouldn't realistically look at something, I didn't include it.

The result is less of a traditional homelab monitoring dashboard and more of a **personal digital home screen**.

## Installation

This dashboard is built for [Glance](https://github.com/glanceapp/glance).

### 1. Copy the configuration

Copy `config.yaml` into your Glance configuration directory.

### 2. Copy the CSS

Copy `custom.css` into the appropriate Glance assets directory.

The configuration expects:

```yaml
server:
  assets-path: /app/assets

theme:
  custom-css-file: /assets/custom.css
```

Adjust these paths if your Glance installation uses a different directory structure.

### 3. Configure your services

The configuration uses environment variables for services that require URLs or API keys.

You'll need to provide your own values for things such as:

```text
OVERSEERR_URL
OVERSEERR_API_KEY
PLEX_URL
PLEX_TOKEN
SABNZBD_URL
SABNZBD_API_KEY
SPEEDTEST_URL
SPEEDTEST_TRACKER_API_TOKEN
QBITTORRENT_IP
```

The included configuration also contains `YOUR_*` placeholders for local network information and credentials.

Replace those with your own values before using the configuration.

### 4. Customize the bookmarks

The bookmarks are intentionally personal, so you'll probably want to replace the URLs and icons with your own services.

Look for entries such as:

```yaml
url: https://your-service.example.com/
```

and replace them with your own URLs.

## Customization

Most of the visual customization is contained in `custom.css`.

The CSS handles things like:

- Combined sidebar sections
- Card borders and spacing
- Calendar styling
- Active Reddit tab styling
- Trending media styling
- Custom widget spacing
- Navigation adjustments

The colors can also be changed directly in the Glance configuration.

For example:

```yaml
theme:
  background-color: 240 8 9
  primary-color: 0 0 100
  positive-color: 100 75 62
  negative-color: 355 72 60
```

## Requirements

This configuration assumes you're using Glance with access to the services used by the widgets.

Some sections are optional. If you don't use a particular service, you can remove the corresponding widget from `config.yaml`.

The Bears schedule widget uses ESPN's public schedule API.

The Trending Media widget uses Overseerr and TMDB data.

The Plex widget requires access to your Plex API.

The NAS storage widget requires access to the Synology DSM API.

## Notes

This is primarily a **personal configuration**, so it isn't intended to be a completely plug-and-play Glance distribution.

You'll need to customize the bookmarks, URLs, API credentials, network addresses, and services to match your own setup.

I also recommend keeping API keys, tokens, and passwords in environment variables rather than putting them directly into the configuration.

## Screenshot

The dashboard is designed around a single-page layout with three main areas:

- **Left:** apps, websites, and media shortcuts
- **Center:** search, news, trending media, sports, and calendar
- **Right:** storage, server/network shortcuts, and a few fun metrics

## Why?

Because sometimes I just want my homelab to look good. 🤷‍♂️

Not everything needs to be a Grafana dashboard.

---

Made with [Glance](https://github.com/glanceapp/glance).
