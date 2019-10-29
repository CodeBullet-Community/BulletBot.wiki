## Introduction

Here we'll be looking at how you can get an Google API key for the bot, so you can use Webhooks. BulletBot doesn't actually need the API to have working YouTube webhooks, but it uses it to resolve a channel or user name to a channel ID.

## Getting a Google API key

1. Go to the Google API Console which is here: <https://console.cloud.google.com/projectselector2/home/dashboard>
2. Create a new project (this might look different if you already have a project):
  ![New Google Project](media/New-Google-Project.png)
3. Choose a name for the project and organization doesn't need to be set.
4. Go to the Marketplace:
  ![Navigate to Marketplace](media/Navigate-To-Marketplace.png)
5. Search `youtube data api v3` and select the first result:
  ![Search `youtube data api v3`](media/Search-YouTube-V3-API.png)
6. Navigate to the project credentials page at <https://console.cloud.google.com/apis/credentials>. (Check that you have still the right project selected, because this link doesn't specify that)
7. Select `API Key` in de `Create credentials` dropdown:
  ![Create API Key](media/Create-API-Key.png)
8. Now copy the API key (blurred out here) and put it into the `googleAPIKey` property in the `bot-config.json` file:
  ![Copy API key](media/Copy-API-Key.png)
9. This is everything you need to do to get it to work. You ofc can can still change the key name and also restrict it to only the YouTube V3 Data API.

Note: Do NOT share the API key with others. Everyone that has the key can freely use your API quota.
