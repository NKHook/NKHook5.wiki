# BTD5 Modding
Bloons TD 5 (BTD5) has had modding capability for years. To understand NKHook5 and the value it can provide, one must first understand BTD5 modding without it. This page is essentially a mini-guide on how BTD5 mods were made in the past, and how NKHook5 can improve the system.

## NewFramework (NFW)
NewFramework is the name of the game engine created by Ninja Kiwi specifically for BTD games. This engine is seen not only in BTD5, but also Battles1, and Bloons Monkey City. It loads assets in a specific folder structure, while also supporting forms of archive formats that can also load resources. Below is an explanation on each of the folders purpose.
```
TODO: Actual folder structure example
```

## NFW Modding
Ninja Kiwi is a company that often distrusts the modding communities around their games, and as such, there is never a first-party solution to modding their games (meaning Ninja Kiwi doesn't ever provide modding support). Interestingly, however, NFW's folder structure is easy to understand and modify, especially in BTD5. Due to this, NFW games are often understood to be the "golden age" of Bloons mods (with the exception of Battles2).

### Editing assets
For the most part, game assets for NFW, such as textures, are in common formats like PNG. This means it is very easy to create texture, audio, etc. hacks for NFW games. However, some texture atlas files are in a strange 'JPNG' format. To any experienced reverse engineerer, its obvious the file format is just a combination of JPEG and PNG formats, with JPEG holding compressed color data and PNG holding alpha channel data. Programs (including NKHook5 and its DevKit) are capable of extracting and rebuilding these formats. As a result, asset editing is fairly simple.

### Editing JSON
NFW games have JSON files to define how towers, and other game objects, should behave. The `Assets/JSON/` folder is valuable since it stores all of these JSON files.