![](http://i.imgur.com/PTPNV6U.png)

# How to setup your Ranks?

The config will **Generate automatically** with settings that are **NOT** helping you to give your players a YouTube Rank.
Here we will explain step by step how to setup a **Single Rank** and **Multiple Ranks**.

## Config.yml

This is the default settings in the config.
![](http://i.imgur.com/bKEQ1yP.png)


### Rank setup.
***

| Config | Example | Explanation |
| --- | --- | ---: |
| name: `'&5Youtube Rank'` | name: `'&5Youtuber'` | <- Take a Name you want. This will shown in the GUI. |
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

#### Example
![](http://i.imgur.com/LL1dbMb.png)


## Multiple Ranks

***

| Ranks | Explanation |
| --- | ---: |
| Default: | Keep Default for your **First YouTube Rank** | 
| name: `'&5Uploader'` | <- Take a Name you want. This will shown in the GUI. |
| subs: `10` | <- Change the **value**. |
| views: `20` | <- Change the **value**. |
| videos: `2` | <- Change the **value**. |
| averageviews: `5` | <- Change the **value**. |
| specialvideos: `0` | <- Change the **value**. |
| promote: |  |
| `- upc updategroup {Player} Uploader` | <- Permission command |
| demote: |  |
| `- upc updategroup {Player} User` | <- Permission command |
| Youtuber: | <- Now you can set the next name. _(now shown in the GUI)_ |
| name: `'&5YouTuber'` | <- Set this to a Higher YouTube Rank of your server. |
| subs: `100` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| views: `2000` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| videos: `75` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| averageviews: `10` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| specialvideos: `1` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| promote: |  |
| `- upc updategroup {Player} YouTuber` | <- set this command to the next YouTube Rank so they will het protion when they reach the requirements. |
| demote: |  |
| `- upc updategroup {Player} Uploader` | <- set this command to the lower YouTube Rank when the YouTuber no longer complete the Requirements. |
| Youtubestar: | <- Now you can set the next name. _(now shown in the GUI)_ |
| name: `'&5YouTubeStar'` | <- Set this to a Higher YouTube Rank of your server. |
| subs: `10000` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| views: `200000` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| videos: `125` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| averageviews: `100` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| specialvideos: `10` | <- you can set the Requirements higher then the first one to let YouTubers get promoted when they reach this **new Requirements** |
| promote: |  |
| `- upc updategroup {Player} YouTubeStar` | <- set this command to the next YouTube Rank so they will het protion when they reach the requirements. |
| demote: |  |
| `- upc updategroup {Player} YouTuber` | <- set this command to the lower YouTube Rank when the YouTuber no longer complete the Requirements. |


#### Example
![](http://i.imgur.com/Ss5tMDr.png)


***


## Special Video's

As you maybe already have seen in the config you can let YouTubers have Special Video's.
![](http://i.imgur.com/ARF52CT.png)

### **What does that mean?**

If YouTubers want to confirm the Requirements of the YouTube Rank or the next YouTube Rank they need to make a Video with a specific text.

**Default** it is set to _None_ so YouTubers **don't** have to do anything to Require it but what you can do is let them set the **Server Ip** in the **Title** or **Description**. 

![](http://i.imgur.com/NNi0p07.png)

for example I used my server Name and IP.

### **But what does the YouTuber needs to do?**

When you set the **Title** and the **Description** they need to Require both. **_When 1 of them is missing it will not be confirmed by the plugin!!_**

![](http://i.imgur.com/UvaKAoo.png)

![](http://i.imgur.com/a9i9Dtg.png)





