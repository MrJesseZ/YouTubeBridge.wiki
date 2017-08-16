![](http://i.imgur.com/PTPNV6U.png)

# How to setup your Ranks?

The config will **Generate automaticly** with settings that are **NOT** helping you to give your players a YouTube Rank.
Here we will explain step by step how to setup a **Single Rank** and **Multiple Ranks**.

## Config.yml

This are the default settings in the config.
![](http://i.imgur.com/bKEQ1yP.png)


### Rank setup.
***

| Config | Example | 
| --- | --- |
| name: `'&5Youtube Rank'` | name: `'&5Youtube Rank'` |
| subs: `10` | subs: `50` |
| views: `20` | views: `2000` |
| videos: `2` | videos: `10` |
| averageviews: `5` | averageviews: `5` |
| specialvideos: `0` | specialvideos: `0` |
| promote: | promote: |
| `- give {Player} DIAMOND` | `- upc updategroup {Player} YouTube` |
| demote: | demote: |
| `give {Player} IRON_INGOT` | `- upc updategroup {Player} User` |

**_For this Example we used the Permission Plugin UltraPermission but use the command you need for your own permission plugin to give the player the YouTube Rank._**







