# saas-idea-pipeline (Reddit Data API client)
Personal, non-commercial research script that reads public Reddit posts
to find SaaS products with traction signals (e.g. revenue / customer claims).
## Purpose
Weekly, low-volume fetches from a fixed list of public subreddits and
search queries. Results are stored locally for private research scoring.
No end-user product is served with this data.
## API use (read-only)
- App type: script
- Auth: OAuth client_credentials (app-only)
- Endpoints used: public subreddit listings and search (read)
- Cadence: roughly once per week, throttled (~1 request/sec)
- Scope: public content only
## This app does NOT
- Post, comment, vote, or message
- Edit profile or moderate communities
- Collect or store private user data
- Redistribute Reddit content publicly
- Train models on Reddit data or scrape at high volume
## Operator
Single maintainer. Runs on a personal machine. Not a multi-tenant
or commercial service.
## Contact
Reddit username: Agreeable_Employ_729
