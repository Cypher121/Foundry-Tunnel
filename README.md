# FoundryVTT over CloudFlare Tunnel (Docker Configuration)

A Docker Compose project designed to expose a [Foundry VTT](https://foundryvtt.com) instance on a CloudFlare-managed domain using a [Tunnel](https://developers.cloudflare.com/tunnel/).

## Prerequisites

* Docker or compatible containerization software must be installed
* Must use Foundry version 13 or higher
* You must own a domain managed through CloudFlare

## How to use

1. Create a new Zero Trust Tunnel for your domain
2. Rename `.env.template` to `.env` and replace the placeholder with the tunnel token from the previous step
3. Add a Published application route for path `*` and service `http://FoundryVTT:30000`
4. Download your preferred version of Foundry VTT, choosing "Node.js" as Operating System, unpack the installation into `fvtt/`
5. If moving from an existing Foundry VTT installation, move the contents of your data folder into `data/`
6. Run with `docker compose up`
