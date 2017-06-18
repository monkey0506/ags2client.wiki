### **History (Preamble)**

When the [AGSteam](http://www.adventuregamestudio.co.uk/forums/index.php?topic=44712.0) plugin was first authored, there was no such thing as [GOG Galaxy](https://www.gog.com/galaxy). When GOG Galaxy was introduced (along with the need for the [AGSGalaxy](http://www.adventuregamestudio.co.uk/forums/index.php?topic=53077.0) client plugin), it became apparent that that a large portion of the code between client plugins would be the same. AGSteam cannot be fully open-sourced/forked, because the Steamworks API is proprietary and requires a non-disclosure agreement with Valve. Instead, the AGS2Client interface allows the bulk of the non-client-specific code to be shared between the client-specific plugins, without overstepping Valve's licensing.

### **Unification**

In addition to sharing the bulk of the plugin code, it is also possible for your [AGS](http://www.adventuregamestudio.co.uk/) games to share their game-client code for achievements, stats, and leaderboards through "unification".

Previously, the AGSteam plugin defined all of its functions and properties inside of the "AGSteam" struct, like:

<pre><code>AGSteam.SetAchievementAchieved("ACHIEVEMENT_01");</code></pre>

If you switched to the AGSGalaxy plugin, "AGSteam" would no longer be defined, and your game would fail to compile. This would lead to ugliness such as:

<pre><code>#ifdef AGSteam_VERSION
AGSteam.SetAchievementAchieved("ACHIEVEMENT_01");
#endif
#ifdef AGSGalaxy_VERSION
AGSGalaxy.SetAchievementAchieved("ACHIEVEMENT_01");
#endif</code></pre>

Instead, with unified builds of both plugins, you could use, for both Steam and GOG Galaxy:

<pre><code>AGS2Client.SetAchievementAchieved("ACHIEVEMENT_01");</code></pre>

You will still need to rebuild your project when changing between plugins, but you won't have to duplicate your calls to set achievements. Just make sure that on the Steamworks or GOG Galaxy backend websites that your achievements have the same name!

#### **Disjoint builds**<a name="Disjoint builds"></a><a name="Disjoint-builds"></a>

You may find that you *don't* want the unified builds. For this reason, disjoint builds of the plugins are provided, which still use the original client name in your game scripts. This is useful for existing projects which used AGSteam before the AGS2Client interface was introduced, or if you have your Steam and Galaxy achievements set up with different names and need to discern between them. GOG Galaxy "Crossplay" may also be a reason to use the disjoint builds, if you want to let players obtain achievements in both Steam and GOG Galaxy at the same time.