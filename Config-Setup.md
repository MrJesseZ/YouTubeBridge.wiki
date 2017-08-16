![](http://i.imgur.com/PTPNV6U.png)

# How to setup your Ranks?

The config will **Generate automaticly** with settings that are **NOT** helping you to give your players a YouTube Rank.
Here we will explain step by step how to setup a **Single Rank** and **Multiple Ranks**.

## Config.yml

This are the default settings in the config.
![](http://i.imgur.com/bKEQ1yP.png)


### Rank setup.
***

| Config | Example | Explanation |
| --- | --- | :---: |
| name: `'&5Youtube Rank'` | name: `'&5Youtuber'` | <- Take a Name you want. This will chown in the GUI. |
| subs: `10` | subs: `50` | <- Change the **value**. |
| views: `20` | views: `2000` | <- Change the **value**. |
| videos: `2` | videos: `10` | <- Change the **value**. |
| averageviews: `5` | averageviews: `5` | <- Change the **value**. |
| specialvideos: `0` | specialvideos: `0` | <- Change the **value**. |
| promote: | promote: |  |
| `- give {Player} DIAMOND` | `- upc updategroup {Player} YouTuber` | <- Permission command |
| demote: | demote: |  |
| `give {Player} IRON_INGOT` | `- upc updategroup {Player} User` | <- Permission command |

**_For this Example we used the Permission Plugin UltraPermission but use the command you need for your own permission plugin to give the player the YouTube Rank._**


### Multiple Ranks

***

| Ranks | Explanation |
| --- | :---: |
| Default: | Keep Default for your **First YouTube Rank** | 
| name: `'&5Youtuber'` | <- Take a Name you want. This will chown in the GUI. |
| subs: `10` | <- Change the **value**. |
| views: `20` | <- Change the **value**. |
| videos: `2` | <- Change the **value**. |
| averageviews: `5` | <- Change the **value**. |
| specialvideos: `0` | <- Change the **value**. |
| promote: |  |
| `- upc updategroup {Player} YouTuber` | <- Permission command |
| demote: |  |
| `- upc updategroup {Player} User` | <- Permission command |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |








