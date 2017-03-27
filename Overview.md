Slack is great for communities but lacks the ability to publish those conversations so it's visible (and linkable) on the public internet.

The other big issue with using Slack for communities is the free plan on Slack limits history to 10,000 messages, which prevents active communities from referring back to anything more than a couple of days earlier.

This project aims to solve both problems.

## Slack-pub

The loophole with Slack's message history limit is that Slack's [data export](https://get.slack.help/hc/en-us/articles/201658943-Export-your-team-s-Slack-history) feature gives you all the data as static JSON files (one file per day per channel) and is available on the free plan as well.

Slack-pub will build an API and frontend to view and search your team's history in the public web.