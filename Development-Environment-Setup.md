# Replt Setup
Documentation coming soon.&trade;

# Local Environment Setup
If you would like to setup a local development environment to work on GolemHeart, here's a short guide to get started. GolemHeart does utilize Replit's built-in database for storing data, so you will need to plan around that in addition to following the below steps.

**1.** Install the latest [node.js LTS release](https://nodejs.org/en/).\
**2.** Clone the GolemHeart repo to your local machine.\
**3.** From the GolemHeart root, run `npm i discord.js dotenv`\
**4.** Create a `.env` file in the GolemHeart root and setup the following environment variables:
> **DISCORD_TOKEN\
> GUILD_ID\
> CLIENT_ID**

**5.** Uncomment line 4 in `index.js`.

Everything should now be ready to go! As a test, run `npm run test` to ensure everything is working.