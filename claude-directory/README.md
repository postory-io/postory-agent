# Postory for Claude

Your AI social media studio, run from Claude. Postory keeps your X, Threads, Bluesky, LinkedIn, Instagram, Facebook,
TikTok, YouTube, Pinterest, Mastodon, Telegram and Discord accounts, drafts, calendar and media library; Claude plans,
writes, schedules and publishes for you, answers the replies and reads your stats. It publishes and replies when you
ask (turn on manual approval in Postory to confirm each publish there); scheduled posts go out later with no further
question, and you can cancel them.
The first time you post to a TikTok account, Claude asks who can see the post; later posts keep your last choice.

## Set up

1. Make an account at [postory.io](https://postory.io), start a plan or the 7-day free trial (a card is needed, nothing
   is charged for 7 days) and connect your social accounts. Without a plan or trial Claude can only write drafts.
2. Install this plugin, then sign in when Claude asks you to (in Claude Code: `/mcp`, choose Postory, Authenticate)
   and pick what Claude may do.

## Your data

The plugin connects to Postory's MCP server (`postory.io`), which keeps your accounts, drafts, calendar and media. Data
goes further only for what you ask or set up:

- posts and replies go to the social networks you connected, and your posts, replies and stats are read from them;
- a file added from your computer is uploaded to Postory's file storage by a one-time link;
- a preview or approval link shows a draft to whoever has it;
- a webhook sends its events to your address, and an RSS feed is read from its address;
- text that Postory writes or formats, and a video it reads, are processed by AI model providers.

Details: <https://postory.io/privacy-policy>.

## Try

- "Draft five posts about our launch and schedule them on weekday mornings next week."
- "What is on my Postory calendar this week?"
- "Which of my posts did best in the last 30 days, and what should I post next?"
- `/postory:plan-week`, `/postory:reply-inbox`, `/postory:daily-brief`

## Help

- No Postory tools: the sign-in step above is not done yet.
- An account needs reconnecting: ask Claude for the connect link.
- Guide: <https://postory.io/features/mcp>. Support: support@postory.io.
- Privacy: <https://postory.io/privacy-policy>. Terms: <https://postory.io/terms>.

Posting comes with your plan (some posts on X also use credits). AI writing by Postory and data refreshes use Postory
credits; saving a draft is free.
