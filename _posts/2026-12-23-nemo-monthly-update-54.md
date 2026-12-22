---

title: Monthly Update 54
description: End of Year Nominations and State of the Switch Port
image: /assets/images/devlog/2026-12-23-preview.png
---

# Monthly Update #54 🎄

Happy Holidays, Sleepyheads! 🎄🎁 I’m writing this update a bit early so that I can make sure it still gets out to you all on time. I might actually publish this one a little early rather than doing it on Christmas Day. This month really breezed by, so hopefully this one won’t be too long. I just wanna make sure to fill you in on the state of the Switch port and also just wish you all a wonderful holiday season to close out 2026.

## Announcements! 📢

But before I get into the Switch port: some exciting year-end announcements! First off, I just wanna let everyone know if you’ve been following along but waiting for a sale to pick up *Little Nemo* on Steam, you can pick up the game for 20% off as part of the Steam Winter Sale.

![img](https://i.kickstarter.com/assets/056/263/904/8bff6710a78d427361b344449b927553_original.png?fit=scale-down&origin=ugc&q=100&v=1797884487&width=700&sig=%2Ff7J%2FtDjTVfkI16ReEegSlIXd3rJg2qJ7x%2FKL7fMsVU%3D)The Steam Winter Sale has Little Nemo at 20% off until January 4th

And if the “Very Positive” rating on Steam wasn’t enough of a recommendation, we have some End of Year award nominations that are very exciting. [New York Videogame Critics Circle](https://nygamecritics.com/) has nominated us for “Best New York Game.” We’re up against *Star Fox* in that category 🤯 (Shout out to Calamity Nolan for spotting this nomination early and sharing with us even before we heard from NYVCC directly).

![img](https://i.kickstarter.com/assets/056/263/915/320de333f72a96a8be2e79c17bfe9498_original.png?fit=scale-down&origin=ugc&q=100&v=1797884582&width=700&sig=P9PbeLQiMb0Kct1ZDvWpoX4eE%2BezsfGTFyrwXFFjcf4%3D)NYVCC's post announcing Little Nemo's nomination for Best New York Game

![img](https://i.kickstarter.com/assets/056/263/913/fff3d931e3648e292048eb7910a757b4_original.png?fit=scale-down&origin=ugc&q=100&v=1797884572&width=700&sig=2hWK0AiDvBWS%2FdVKIQToB0aesXx2r%2FIRl0pzehPb0NI%3D)I'm proud to be able to add these laurels to the game's Steam page as well.

And we’ve also been nominated for best Metroidvania of 2026 by Game Observer! (They [reviewed the game](https://gameobserver.com/little-nemo-and-the-guardians-of-slumberland-review-a-little-dream/) back at launch).

![img](https://i.kickstarter.com/assets/056/263/921/428147ff43e1fadb48133f6f2b0c9e4a_original.png?fit=scale-down&origin=ugc&q=100&v=1797884662&width=700&sig=tNknvC5kAD8rKmOQrBT8WsEZkmxPINV4TzkyxPNZ1es%3D)Game Observer's post announcing our nomination for Best Metroidvania

And the final announcement, this one is a bit late, but I finally received my physical version of the issue of [Debug Magazine](https://www.teamdebug.com/) with the 4.5/5 star review of *Little Nemo*. I know I mentioned this before when I first found out about it, and shared how cool it is to be included in a publication like this, but actually seeing and holding it is so exciting. You can see the glowing review for *Little Nemo* right next to similarly high praise for *Mina the Hollower*. 

![img](https://i.kickstarter.com/assets/056/263/925/f96db7a17b84663fa6fd2cb52ef665b8_original.png?fit=scale-down&origin=ugc&q=100&v=1797884702&width=700&sig=91%2Fbg7fo353HxhE5ONjI6D%2BdxT1fdk0lR1c18mhrA4o%3D)A beautiful two-page spread with a glowing review in Debug Magazine

It’s just been a really exciting month to see this praise and love for *Little Nemo* and to be favorably compared with titles that dwarf us in terms of both team size and scope of game. And for those of you that have already played through on Steam, if you didn’t already leave a review, this is probably a good time to remind you to consider doing so! We’re almost up to 100 reviews, and it would be nice to hit that 3 figure target!

Okay, let’s get on to the actual work I’ve been doing (as well as what’s to come)!


## Switch Port Updates 🎮

This month the GPU optimizations continued and more or less finished up as I got the last few domains’ backgrounds converted to shaders to help improve performance on the Switch. These last few domains ended up being fairly challenging, but we got through it all more or less to schedule. And, heads up: there will be some **minor domain spoilers** in here as I get into some of the domain background details, so proceed with caution in this section.

### Finishing the Background Shaders

The Valley of Silence has a relatively simple background to convert to a shader, but the snow and aurora borealis are fairly intensive on the GPU just on their own. And there are a few problems with those two elements:

- They are based on Unity’s Particle Systems and it would be very difficult to incorporate them into our background shader (and likely not even improve performance).
- The snow is designed to render in front of the midground elements, so it can’t be a part of the domain’s background (whi*c*h of course always renders behind the midground).
- Some environmental elements change room to room, rather than being the same throughout the domain (unlike our domain backgrounds).

So to improve performance for these elements, I introduced another new Renderer Feature, similar to what I described in [last month’s update](https://diesoft.games/2026/11/27/nemo-monthly-update-53.html#a-new-renderer-feature-) (which renders the backgrounds at lower resolutions), but this one is more generalized and allows for transparency which the background shaders do not.

With all of these elements in the Valley of Silence, I have had to scale things down fairly aggressively, but luckily the snow actually looks best when it’s a little blurry (it’s parallax suggests it’s not at the midground camera plane, so it makes sense to not be in focus).

In the end though the background is rendering at 60fps on Switch hardware in the Music Player, as you can see here [in this video](https://youtu.be/fCkugG4NNRA).

We also needed to take advantage of this new renderer feature for the background of the Palace because the interior spaces have some fairly complex prefabs that need to be converted to shaders as well as the standard distant background. The Palace interior shader is actually fairly complex because some of the details of the interior change based on the neighboring rooms (such as the green marbling at the base of the wall that you can see in the animation below because there is no room below that one).

![img](https://i.kickstarter.com/assets/056/275/517/7e3b63852c23615a4a42f14341ac6df6_original.webp?fit=scale-down&origin=ugc&q=92&v=1797957838&width=700&sig=QjO5iPEgtuuSDoB3NhsCnaE6vOMoSamtL8E3bhd0n24%3D)Interiors use a secondary, nearer background layer over top of the distant background, which you can see here as Nemo transitions from inside to outside.

And I had one other domain I worked on that needed some fairly complex logic added to the background shader to allow for rotational logic similar to what we do with the hills in Dreamswept Plains, but a bit more advanced. And it has a full screen shader effect that is taking advantage of the new renderer feature. But with that all done, things are in great shape now with respect to GPU performance on the Switch.

### Back to CPU Performance 📊

With that taken care of, the development build on the Switch dev kit is often running at 50-60fps, with some more severe dips when we are loading in content around the player due to world traversal. I went ahead and got started with profiling and getting a clearer picture about what’s preventing us from hitting a solid 60fps. Earlier in the year, the CPU optimizations I was doing were more straight-forward and I was just improving very unoptimized systems. But from here, the optimizations will be a bit trickier and I’ll need to make sure the way we’re running all of our ECS Systems makes sense for how many worker threads we have and how saturated the main thread is with work. So the CPU optimization work to come will be very Switch-focused, and may not help the other build targets much or at all.

Even in this state though, while visually it feels kind of bad to be dropping frames so frequently, the input latency and just general game feel is really good on the Switch. So once I can get these lats performance issues ironed out, I’m gonna be really proud of what's been accomplished on this hardware.

### Miscellaneous Bug Fixes 🪲

I’ve been doing a lot of playing through the game on Switch, both docked at 1080p and handheld 720p, because I know some things will pop up on Switch that either simply didn’t reproduce on other devices, or were just harder to notice on PC. I’ve already caught several bugs: wall clinging enemies detaching from walls and then just walking through the air, issues with the camera and Leo the cat popping-in when first starting up the game and showing Nemo’s bedroom, and a few other little things.

Doing all your own QA can get pretty exhausting, but it’s also really cool to finally be actually playing the game on Switch. I do wish I had a good way to enlist the help of playtesters like we did for the PC launch, but we’re very limited due to the proprietary hardware restrictions of the Switch dev kit. But perhaps I can find a way to push a build to the playtesting branch that is at least very similar to the Switch build.

I’ve still got a list of other bugs that I spotted that need fixing, so we’ll be continuing on with the bug hunt into next month. I’ve also been able to reproduce the 'Blue Moon counts displaying incorrectly on the World Map' bug that PC users have reported (and which I hadn’t been able to reproduce), so hopefully we can get that one sorted soon. 

## Timeline Update 🕰️

So we’re heading into 2027 with a Switch port that is looking pretty good right now, but it’s still got a little more work to do, so it’s a bit too early to talk about a date yet. I’m also keeping an ear out for launch opportunities in the first half of 2027: that is any sort of digital event that we could use to help generate buzz for the Switch launch. This year we timed our Steam/PC launch to line up nicely with the Steam Next Fest, but for the Switch launch, we don’t have anything like that lined up just yet, and that’s going to be important when settling on a date.

So this year, as I finish up with the performance optimizations, I’ll be working on a launch plan and doing the remaining feature work (Bestiary and In-Game Artbook). I’ve also got a few other nice-to-have things I’d like to work on. One of them, I’ve mentioned before, but I’d love to get feedback from you all that plan on playing on Switch: how excited would you be for in-game Achievements on the Switch version? I suspect that’s fairly compelling, but also, there’s not a pre-existing culture of Achievements on the Switch, so maybe Switch players care less about that. Please let me know in the comments or in [Discord](https://discord.com/invite/9NymgSJAVp).

Another feature I’m hoping to work on is a minor overhaul of the Max Rank mode. This is something I’d love to hear from PC players about. To sum up my thoughts: I think the behavior of the “bullets” that come out of defeated enemies at Max Rank could be overhauled. Because they emit from the enemies (which tend to be in front of you when they die), players tend to simply retreat from them after defeating an enemy, or just forget about them and walk right into them. I’m very interested in overhauling how those “bullets” function to make them more fun to dodge and less likely to run into. Let me know if you have thoughts on that!

So we have some more optimization work and some features to implement before we can begin the process of getting through Nintendo’s Lot Check process, but things are looking pretty solid right now. I’m feeling much better about all of it having wrapped up all that GPU optimization and seeing how successful it all was.


## That’s It For 2026 🥂

Okay, I’ll wrap this up by wishing you all a very Happy New Year! I’m a little early as New Years Day isn’t for at least a week after this post goes live, but I probably won’t be working much or at all this next week between Christmas and Near Years, so you won’t hear from me until the new year! Stay safe and warm, and I hope you all get to have a most wonderful holiday season with whoever is nearest and dearest to you.

-Dave

![img](https://i.kickstarter.com/assets/056/033/136/c637b6042e4ec752143e631e5914098c_original.png?fit=scale-down&origin=ugc&q=100&v=1795800045&width=700&sig=UVu1YzfSFlzjYmunwTyPIb9HU63I5P3%2Bf9%2BcHjCgWtc%3D)
