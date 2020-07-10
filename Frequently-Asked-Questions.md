## Can you support version X? / I have a crash/bug/problem on version X!

We will only support two versions at any one time: the _Active_ version, and the _LTS_ version, as can be seen in the [readme file][readme].

#### If you are asking for any support for an unsupported version: *We cannot and will not help you.*

Only critical, _absolute game stopping_ fixes will be released for older versions, but they will never be supported. If you need support, _please update to a modern version of Minecraft_.

## I have a crash/bug/problem with OptiFine / OptiForge!

We cannot help you with issues regarding OptiFine. OptiFine is a closed-source project, and it is almost impossible to debug most issues without the source code, which is in the sole possession of sp614x, the mod's author. Please report your issues to the OptiFine issues tracker, [OptiFine subreddit][ofreddit], or their Discord.

## I have a crash/bug/problem with SpongeForge!

The Sponge project is not officially affiliated with the Forge project. Please redirect any issues and questions you have to the [Sponge forums][sponge].

## I have a crash/bug, and none of the above applies!

Please report your crashes and bug reports to the [Forge Support Forum][supportforum] first. Post your log files (`debug.log` for most issues) to a pastebin site ([Pastebin][pastebin], [Hastebin][hastebin], [GitHub Gists][gists]). The issues tracker is only for final, confirmed bug reports, and complete feature requests.

## Where can I find mods for Forge?

Search the [Minecraft CurseForge][curseforge] websites for mods created using Forge. It is the most trusted website for Minecraft mods, and most mods are only posted to CurseForge.

**Do not download or install any mods from untrusted places.** Many websites are scam websites, whose downloads are either illegally reposted, outdated, and/or packed with _malware and viruses_. For more information on these kinds of websites, see the [Stop Mod Reposts website][stopmodreposts].

## I have a suggestion/new hook/new feature request...

Please first post your suggestion to the [Forge Suggestions Forums][featureforum], and fully flesh out your suggestion/feature request. Once your suggestion is completely thought out and you are sure that there is no better way to achieve what you are requesting, then you may file a feature request on the issues tracker. 

If you can write the code, please submit a Pull Request, and it will be reviewed by other people before it is integrated into Forge. See the wiki page on [contributing to Forge][contribute].

## I want to do something, but nothing works for me / but I don't know what to do!
  1. Create your own code
      * Create your own custom code, by extending, implementing, or overriding vanilla classes.
  2. Use utilities and events provided by Forge
      * Forge provides a wealth of utilities, helpers, and events to help modders. Consult the [official documentation][forgedocs].
  3. Ask others
      * Ask on the [Modder Support Forum][modderforum]; other people may have different and better ideas on how to solve your problem.
  3. Creating an Access Transformer
      * Access Transformers allow modders to convert private and/or final fields and methods into public ones. See its [documentation][ATdocs] for details.
  4. Use Java Reflection
      * Reflection is the ability of a program to modify itself. This is an advanced topic; please research before doing this.
  5. Submitting a PR to Forge
      * Forge is a community-driven open-source project, and we appreciate your help in continually adding features to it! Please follow the previous section on submitting suggestions and features.

[readme]: https://github.com/MinecraftForge/MinecraftForge/blob/1.15.x/docs/README.md
[ofreddit]: https://www.reddit.com/r/Optifine/
[sponge]: https://forums.spongepowered.org/
[curseforge]: https://www.curseforge.com/minecraft/mc-mods
[stopmodreposts]: https://stopmodreposts.org/
[supportforum]: https://forums.minecraftforge.net/forum/18-support-bug-reports/
[modderforum]: https://forums.minecraftforge.net/forum/70-modder-support/
[featureforum]: https://forums.minecraftforge.net/forum/8-suggestions/
[ATdocs]: https://github.com/MinecraftForge/AccessTransformers/blob/master/FMLAT.md
[contribute]: https://github.com/MinecraftForge/MinecraftForge/blob/1.16.x/docs/CONTRIBUTING.md
[forgedocs]: https://mcforge.readthedocs.io/en/latest/
[pastebin]: https://pastebin.com/
[hastebin]: https://hastebin.com/
[gists]: https://gist.github.com/