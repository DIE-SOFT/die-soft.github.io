---

title: Monthly Update 53
description: More GPU Optimizations and a Peek at the Artbook
image: /assets/images/devlog/2026-11-27-preview.png
---

# Monthly Update #53🦃

Happy Thanksgiving to those of you that are celebrating it this week, and also Happy Black Friday for those of you that don’t work in retail. 😜 I’m probably not gonna do too much work today, but I did want to make sure to get the monthly update out for everyone. I will try to keep this one a little shorter since I really only have one or two major topics I want to cover and I imagine a lot of you are reading this on your phones while traveling and visiting family.

But before I get into it, I thought I’d share another minor personal update because I had another incident that slowed me down a little ([last month](https://diesoft.games/2026/10/30/nemo-monthly-update-52.html#personal-life-stuff) you’ll recall I shared how I lost at least a week of time due to illness): while washing some dishes a glass shattered and managed to slice my hand open enough that it needed some stitches. Luckily the damage was just to the skin, but it’s on my right index finger knuckle, so I need to avoid using that finger to help prevent it from opening back up while it heals. It’s mostly only been a problem in that it’s slowed down my WPM when typing because my middle finger has to serve double duty typing on behalf of the index finger I’m trying to avoid using. So other than that work has continued this month and I think I’ve made some good progress. Let’s get into it!
 

### GPU Optimizations Continue 🛠️

[Last month](https://diesoft.games/2026/10/30/nemo-monthly-update-52.html#gpu-optimizations-️) I figured out a way to greatly improve GPU speeds by rendering domain backgrounds as custom shaders rather than using a prefab full of Sprite Renderers. At that time, I had only proved it out by converting the Dreamswept Plains background, so I continued work on the other domains this month. Just getting a framework for how to do this conversion and the core logic was a big part of the work, so I was confident the other domains would go much quicker. Indeed, after working on them all month, we’re about 65-70% done with the background conversions to shaders.

But as I was converting the Mushroom Marsh background, I discovered some backgrounds simply have so many layers that even as custom shaders, they still exceed our GPU budget. The Marsh background looks simpler than most, but it actually has many more layers than the Dreamswept Plains background. It has fewer *assets*, but it relies on heavy reuse and layering to create its sense of depth and atmosphere.

I spent some time trying different solutions in the core HLSL logic to try to speed things up, but it was clear I was simply hitting a limit where what I want to visually achieve and what the GPU can do are not meeting in the middle. The only solution from here was to reduce the render resolution of the background.
 

#### Custom Rendering Resolution 🖥️

To reduce our background’s render resolution, instead of rendering the shader to the screen, we render to a temporary Render Texture at some arbitrary size smaller than the screen, and then we upscale that texture to full size with bilinear sampling and render it to the screen. This gives us a result that can be significantly cheaper but generally looks a little softer. Depending on which domain’s background we’re talking about, this softening can actually be fairly hard to notice or even look a little better. For instance, the Mushroom Marsh background already has a bit of a gaussian blur baked into the assets, so we can use a fairly low render resolution before it becomes noticeable.

So what we’re after is a way to define custom resolution scaling for our backgrounds, and importantly, we’re going to want independent scales for each domain. Some will want to continue to render at native resolution, some will scale down quite low very gracefully, and most others will fall somewhere in between. We need to be able to decide on each domain’s scaling amount independently based on the background’s visual needs and the performance impact of that background. To make all of this happen, we’re going to need a bit more infrastructure work.
 

#### A New Renderer Feature 🧑‍💻

The best way to achieve all of this is to develop a new Renderer Feature. These are a Unity feature that allow us to do a custom rendering function at a very specific time in the rendering pipeline. Before now, Little Nemo only had a single Renderer Feature, which is for the game’s dynamic fluid/wind system (this is used for things like the gunk in Mushroom Marsh and the bushes swaying as you pass by them). These can be very powerful, but require a bit of work to get set up.

For those of you that want all the technical details, here’s how the whole thing works:

- Our URP settings (we have two versions, one for Switch and one for everything else) add the Renderer Feature to our pipeline and specify all of the relevant settings.
- The feature’s settings include a list of per-domain settings for each background. Each of these allows us to specify the render scale for that background and includes references to the relevant materials.
- Each room now includes a quad Mesh Renderer using a layer unique to that domain (e.g. “DreamsweptPlainsBG”).
- The Renderer Feature determines which domains are on screen (based on the aforementioned Mesh Renderers and which layer they are using) and then does a Render Pass to a custom Render Texture target for each that appears on screen (it’s usually only one, but can be up to two while transitioning between domains).
- For each of those domains that appears, we use the relevant background shader material to render the background to a Render Texture at the scale specified. This outputs a fully opaque image at that scale (in actuality though the alpha is hijacked to represent the emissive output which would normally be in the Mask Texture, but we only have one texture available).
- The resulting texture is then set as the Main Texture for the display material for that domain, which is then responsible for rendering that texture at full-screen size (and for piping the alpha into the Mask output’s green channel).

Once I got all of that set up, I discovered something very interesting: despite being worried about an overhead cost of the Renderer Feature, even if we render at 1.0 render scale, it’s actually *cheaper* to render backgrounds using this renderer feature. That was a bit surprising for me and I’m not entirely sure why that's even the case, but it’s definitely a real and decently substantial improvement.

Here's a very tall image of a portion of the Crystal Caverns background at various render scales so you can get a sense of what it's doing. As you scroll down, notice how more crisp elements like line art start to look worse more quickly than blurrier elements.

![img](https://i.kickstarter.com/assets/056/033/078/3a7ba1c4b0befb86375dad4194319447_original.png?fit=scale-down&origin=ugc&q=100&v=1795799672&width=700&sig=gWHRWLZsSvEkldlZMdXLA0SlsF5rYWeoFbMlmQh0gfU%3D)The Crystal Caverns background 700px wide crop shown at various scaling levels (I think 0.75x is a good compromise for this one). This background also adds a bit of noise texture, which starts looking bad at lower resolutions as well.

When we start dropping render scales to 0.75x, 0.5x, or even 0.25x we start saving massive amounts of time on the GPU. Because these background shaders need to do a lot of work for every single pixel on the screen, reducing the pixel size of your render target by 0.5x means you’re only doing a *quarter* of the work (much like how a 4K image represents four times as many pixels as a 2K or 1080p image). This also gives us a lever to adjust if we find certain domains need a little more leeway with GPU timing.

In the above example, I decided that 0.75x was a good target (because the Crystal Caverns background has plenty of line art), but the Mushroom Marsh background holds up well down to even 0.25x.
 

### What’s Next?🔮

Of course the first order of business is finishing with the rest of the domain’s backgrounds, which I think I should be able to do in the first half of December. But what comes after that?

Once all of the backgrounds, which are currently the biggest GPU timesinks, are under control, I’ll need to step back and analyze performance again. My hope is that GPU performance will be under control after that, but I’m sure I’ll find some other things here and there that need addressing. So that will be the first order of business: go through the game and find any remaining GPU timesinks I didn’t already know about and get them cleaned up.

But once that is done, will the game be ready for Switch? Not quite yet. After getting the Dreamswept Plains GPU time under control and playing a bit, we can indeed hit 60fps on Switch, but we’re also still hitting some CPU bottlenecks when we load in content around Nemo. So I’m going to need to analyze what is still contributing enough to that that we’re not able to stay locked at 60fps. But I’m pretty happy with how things have been going since figuring out a plan for getting the backgrounds under control.

Once that performance is under control, there are still a few features that remain which I’ve talked about before: the Bestiary and the Artbook. The Bestiary will take a bit of work, but I’m hopeful I can keep the system relatively simple so the major timesink for that is in developing the UI for it. As for the Artbook, I’ve been working a bit on it lately, so I’ll share a bit about it…
 

### The Artbook 🎨

I found a layout I’m fairly happy with and have been writing a lot of the copy. I know it’s an artbook and should perhaps be light on the words, but I find there are a lot of interesting details behind the art, so I think sharing sketches, final assets, sprite sheets, and other visuals along with text describing it will be the most fun. Here’s a peek at a two-page spread to give you an idea of what I’m thinking:

![img](https://i.kickstarter.com/assets/056/033/110/86376df7424f80a3738aefa92f558799_original.png?fit=scale-down&origin=ugc&q=100&v=1795799900&width=700&sig=4fOXymffcTmrx%2Foo%2F0vnCGUH%2Bk0abgSpokK1JpSpRh0%3D)A page from the Little Nemo Artbook. This one has a lot of text, but shows off the general layout nicely.

What do you think about how it’s looking so far? I’m looking forward to putting together some more art-focused looks at each domain’s environments (I’m thinking of two-page spreads of the backgrounds for each). It’s actually a lot of fun working on this, though it is a bit easy to get caught up on all the details of getting the layout just how I like.

Ultimately this will take the form of a PDF for Kickstarter backers and will also be in-game, unlocking as you progress through the game.
 

#### Dev Time on the Artbook?

Surprisingly, I had to do a bit of engineering work for the sake of the artbook this month. In the above example I shared, you can see in the upper right corner that I featured an enemy sprite that uses my custom coloring shader. The tricky thing about that is getting a full resolution sprite from the game, *with transparency*, is pretty tricky. I actually needed to make a custom editor script that renders out to a png for me. So now, from a dev scene I have in Unity, I can set up a sprite I want, with whatever coloring style I need, and export it (along with the white outlines that characters have) all with transparency so it can sit neatly on the page.

![img](https://i.kickstarter.com/assets/056/033/290/a764a22e879d93adfc8a8de3258f61ab_original.png?fit=scale-down&origin=ugc&q=100&v=1795800927&width=700&sig=3Lh3VNN6B4JM9fhiaSo9K0c%2FY%2BdXsTqm1Ou5sfph9Go%3D)Here's a closer look at that image featured in the artbook page up above. Depending on how exactly you're viewing this update, you may or may not be able to appreciate this PNG's transparency.

Once I had that, I also made another quick tool that allows me to do the same, but for an entire sprite sheet. This is kind of nice for something like what I wanted to do here where I show off one of Nemo’s many sprite sheets.

![img](https://i.kickstarter.com/assets/056/033/126/879fdd9bfded232e629cee6ea3ac920d_original.png?fit=scale-down&origin=ugc&q=100&v=1795799959&width=700&sig=GyG4I7judS7JQvXsQKcBoV94eXX5hEtbXsMJsGljloQ%3D)Another page of the Artbook, this one showing off some Nemo sprites and early sketches.

It looks much less impressive if I only show the main texture or the mask channel alone, so now I can render it colored exactly as it will ultimately look in-game. These are going to be essential for getting the captures I need for the book.

![img](https://i.kickstarter.com/assets/056/033/308/d04e69bf9f75cfbb6477843030e9018c_original.png?fit=scale-down&origin=ugc&q=100&v=1795801077&width=700&sig=UBaeTLY7RJzYEAaNTK90nTnmbYHA7ZBQJ3oWLuK4NP4%3D)Here's one of Nemo's jump frames rendered as a PNG with correct transparency for the first time using these tools!

Okay, I said I was going to try to keep this one short, but it looks like I somehow wound up managing to go as long as usual just on these two topics, so I should go ahead and wrap it up.
 

### That’s it for this month! 👋

I hope everyone has a wonderful start of the holiday season. My next update is slotted for Christmas Day since that falls on the final Friday of the month, but I might adjust the timing and save it for the following week. But until then, I’m wishing you all a wonderful holiday season and I’ll be back with another update around Christmas time with some plans of what we’re thinking for Switch release scheduling going into 2027. Thanks so much everyone for reading and commenting! 🙌

-Dave

![img](https://i.kickstarter.com/assets/056/033/136/c637b6042e4ec752143e631e5914098c_original.png?fit=scale-down&origin=ugc&q=100&v=1795800045&width=700&sig=UVu1YzfSFlzjYmunwTyPIb9HU63I5P3%2Bf9%2BcHjCgWtc%3D)
