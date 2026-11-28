# LoopNet API integration and MCP server: connect LoopNet to ChatGPT, Claude and any AI agent

**LoopNet API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your LoopNet account.** LoopNet has no public API, no official MCP server and no ChatGPT or Claude app; CoStar licenses its data to enterprises only (checked 26 Nov 2026). Cotlet.dev connects your own signed-in LoopNet account to any AI agent, so you ask in plain words and the AI helps you manage commercial listings and leads.

## What you can ask

> List this week's leads on my LoopNet listings and flag the ones that look like scam inquiries.

> Copy every new LoopNet lead with name, email, phone and property into my CRM sheet.

> Pull views, leads and favorites for each of my listings this week and draft an update for each owner.

> Check my LoopNet listings for empty required fields, old photos or prices that differ from my sheet. List what to fix.

> Change the asking rent on Suite 200 to $24/SF and mark Suite 310 leased. Show me the changes before saving.

## What commercial brokers and property owners ask their AI to do in LoopNet

From commercial brokers and property owners' posts on Reddit, forums, review sites and the LoopNet help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Screen listing leads for scams | "List this week's leads on my LoopNet listings and flag the ones that look like scam inquiries." | Daily |
| Leads into my CRM or sheet | "Copy every new LoopNet lead with name, email, phone and property into my CRM sheet." | Daily |
| Weekly report for each owner | "Pull views, leads and favorites for each of my listings this week and draft an update for each owner." | Weekly |
| Fix incomplete or stale listings | "Check my LoopNet listings for empty required fields, old photos or prices that differ from my sheet. List what to fix." | Weekly |
| Update price or availability | "Change the asking rent on Suite 200 to $24/SF and mark Suite 310 leased. Show me the changes before saving." | When you ask |
| First call on new listings | "Every morning check my saved LoopNet searches and list new listings that match, with the broker's contact." | Daily |
| My listings in a sheet | "Put all my active LoopNet listings in a sheet with address, size, price and status." | Your own endpoint, called from a sheet or n8n |
| Email campaign for a new listing | "Draft a CDX Mail campaign for my new retail listing to my contact list. Send nothing before my OK." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## LoopNet API

LoopNet has no public API for brokers or owners; CoStar licenses its data to enterprises only, and LoopLink is a paid listings widget, not an API (checked 26 Nov 2026). With Cotlet.dev you build your own LoopNet API: show your AI agent a job once in your signed-in LoopNet account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/loopnet

Endpoints you can build in a few minutes (none of them exists until you build it):

- `new-leads`: Leads since a date with name, email, phone and listing
- `my-listings`: Active listings with address, size, price and status
- `listing-performance`: Views, leads and favorites per listing for a period
- `saved-search-new-listings`: New listings from a saved search
- `listing-missing-fields`: Listings with empty required fields
- `data-room-activity`: Who signed the NDA and opened the Data Room
- `update-listing`: Change price or availability after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/new-leads`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its LoopNet tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"loopnet":{"command":"uvx","args":["loopnet-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t loopnet-mcp .
docker run -i --rm -e COTLET_API_KEY loopnet-mcp
```

Tools: `loopnet_guide`, `loopnet_status`, `loopnet_open`, `loopnet_read`, `loopnet_click`, `loopnet_type`, `loopnet_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install loopnet-mcp        # or run it once: uvx loopnet-mcp connect
loopnet-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 loopnet_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 loopnet_agent.py status    # is LoopNet ready in your Cotlet.dev account
python3 loopnet_agent.py guide     # LoopNet screens and sign-in link
python3 loopnet_agent.py read      # open LoopNet, read the page, close the browser
python3 loopnet_agent.py tools     # list Cotlet.dev tools
python3 loopnet_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in LoopNet

These are real jobs LoopNet users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in LoopNet account.

### Leads and inquiries

#### Can AI tell me which LoopNet leads are real and flag the scam inquiries?

Yes. With Cotlet, ChatGPT or Claude reads each lead on the Leads page of your signed-in LoopNet account, with company, email domain and message, and flags signs of a scam. Nothing is answered or sent. You decide what to reply.

Ask your agent: "List this week's leads on my LoopNet listings and flag the ones that look like scam inquiries, with the reason for each flag."

As an API endpoint: Yes. Do the check once with your agent in Cotlet and save it as an endpoint, then call it every morning from n8n, Make or Zapier to get the flagged leads in Slack or email.

#### Can I get LoopNet leads into my CRM without Zapier and email parsing?

Yes. LoopNet has no Zapier app, and its Leads page exports one listing at a time. With Cotlet, your agent reads the Leads page of each listing in your signed-in account and copies name, email, phone and property into your CRM or a sheet.

Ask your agent: "Copy every new lead from my LoopNet listings into my CRM sheet with name, email, phone and property. Skip the ones already in the sheet."

As an API endpoint: Yes. Save the lead copy as an endpoint in Cotlet, with a since date as input, and call it every morning from n8n, Make or Zapier to add new leads to your CRM.

### Reports and owners

#### Can AI pull views, leads and favorites for each LoopNet listing and draft an update for each owner?

Yes. LoopNet's Listing Performance reports show views, leads and favorites per listing. With Cotlet, ChatGPT or Claude reads them for the week in your signed-in account and drafts one update per owner. Nothing is sent until you say yes.

Ask your agent: "Pull views, leads and favorites for each of my LoopNet listings this week and draft a short update for each owner."

As an API endpoint: Yes. Save the weekly numbers as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to email each owner their report.

#### How do I see who viewed my LoopNet listing?

Partly. LoopNet's Listing Performance reports and the Listing Dashboard export show counts of views, leads and favorites, and the Data Room reports who signed the NDA. The help centre shows no list of named visitors. With Cotlet, your agent reads those reports for you.

Ask your agent: "Show how many views, leads and favorites each of my LoopNet listings got this month and who opened the Data Room."

As an API endpoint: Yes. Save the view and Data Room numbers as an endpoint in Cotlet and call it from n8n, Make or a script every Monday.

#### How do I export my LoopNet listings to Excel or a sheet with address, size, price and status?

Yes. LoopNet's Listing Dashboard has an Export button for a detailed report of your listings. With Cotlet, your agent can also read each active listing in your signed-in account and keep a sheet of address, size, price and status up to date.

Ask your agent: "Put all my active LoopNet listings in a sheet with address, size, price and status."

As an API endpoint: Yes. Save the listing export as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to refresh a Google Sheet.

### Listing upkeep

#### Can AI check my LoopNet listings for empty fields, old photos or prices that differ from my sheet?

Yes. With Cotlet, ChatGPT or Claude opens each listing in your signed-in LoopNet account, checks the required fields and photos, compares the price with the sheet you give it and lists what to fix. Nothing changes in LoopNet.

Ask your agent: "Check my LoopNet listings for empty required fields, old photos or prices that differ from my sheet. List what to fix for each listing."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get the fix list by email.

#### Can I change the asking rent or mark a suite leased on LoopNet with AI, and automate listing updates?

Yes. With Cotlet, ChatGPT or Claude opens the listing in your signed-in LoopNet account, makes the change, such as a new rent or a leased status, and shows it to you first. Nothing changes until you say yes.

Ask your agent: "Change the asking rent on Suite 200 to $24/SF and mark Suite 310 leased. Show me the changes before saving."

As an API endpoint: Yes. Save the update as an endpoint in Cotlet, with the suite and the new price as inputs, and call it from n8n, Make or a script after your OK.

### Prospecting and marketing

#### Can AI check my saved LoopNet searches every morning and list new listings with the broker's contact?

Yes. With Cotlet, your agent opens your saved searches in your signed-in LoopNet account each morning, lists the new listings that match and adds the listing broker's contact. It only reads. Nothing is sent or changed.

Ask your agent: "Check my saved LoopNet searches and list new listings that match since yesterday, with the broker's name, phone and email."

As an API endpoint: Yes. Save the saved search check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the new matches in email or Slack.

#### Can AI draft a CDX Mail campaign in LoopNet for my new listing?

Yes. LoopNet's CDX Mail shares your listings by email. With Cotlet, ChatGPT or Claude builds the campaign for your new listing in your signed-in account and picks your contact list. Nothing is sent until you say yes. Check LoopNet's own rules before you allow a send.

Ask your agent: "Draft a CDX Mail campaign for my new retail listing to my contact list. Send nothing before my OK."

## Questions from LoopNet users

**Does LoopNet have an API?**

LoopNet has no public API for brokers or owners; CoStar licenses its data to enterprises only, and LoopLink is a paid listings widget, not an API (checked 26 Nov 2026). With Cotlet.dev you build your own LoopNet API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/loopnet

**How do I connect LoopNet to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to LoopNet once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no LoopNet API key.

**Is there a way to use Claude with LoopNet?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own LoopNet account.

**Is there a LoopNet MCP server?**

LoopNet has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own LoopNet account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get LoopNet leads into my CRM without Zapier and email parsing?**

LoopNet has no public API (checked 26 Nov 2026). Your AI reads new leads on your listings in your signed-in LoopNet account and copies name, email, phone and property into your CRM or a sheet, or you build an endpoint and call it from n8n or Make.

**Can AI tell me which LoopNet leads are real?**

Yes. Your AI reads this week's leads on your listings and flags the ones that look like scam or fishing inquiries, with the reason, before you spend time on them.

## Find it on

- [LoopNet on Cotlet.dev](https://cotlet.dev/integrations/mcp/loopnet?utm_source=github&utm_medium=readme&utm_campaign=loopnet&utm_content=find)
- [PyPI package loopnet-mcp](https://pypi.org/project/loopnet-mcp/)
- [Odel](https://odel.app/modules/cotlet/loopnet)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/loopnet/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/loopnet?utm_source=github&utm_medium=readme&utm_campaign=loopnet

Start free: https://cotlet.dev/signup?app=loopnet&utm_source=github&utm_medium=readme&utm_campaign=loopnet
