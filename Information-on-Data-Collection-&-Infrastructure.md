# Application Details

## What does your application do? Please be as detailed as possible, and feel free to include links to image or video examples.

# Data Collection

## Tell us more about the data you store and process from Discord.

### What Discord data do you store?

### For what purpose(s) do you store it?

### For how long do you store it?

### What is the process for users to request deletion of their data?

# Infrastructure

## Tell us more about your application's infrastructure and your team's security practices.

### What systems and infrastructure do you use?
The bot is written in Python and runs on the discord.py library. The database is a MongoDB database, and connections between the bot and database are handled using PyMongo. The bot in production runs on an AWS EC2 instance.

### How have you secured access to your systems and infrastructure?
All calls to the database are fully sanitized, and can only be accessed via a set amount of preset commands. There are no back doors to access the data.

### How can users contact you with security issues?
The bot is also open-source on GitHub, and so users may contact the developer directly via an issue or pull request.

### Does your application utilize other third-party auth services or connections? If so, which, and why?
The bot uses the official public APIs of osu!, Reddit, and AniList, including a trusted unofficial API for MyAnimeList. All of these APIs are required for public data collection in various functions of the bot.