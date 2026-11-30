---
layout: single
title:  "Dong - Pong Clone"
date:   2026-07-18 09:33:00 -0500
last_modified_at: 2026-11-29 20:49:00 -0500
header:
    image: "/assets/images/DongPongClone/dong_header_xlarge.png"
categories: games
---

~~a simple clone, nothing more.~~

---

[**Dong - Pong Clone**](https://advance2112.itch.io/dong-pong-clone) was made in 9 days for the [Godot Wild Jam #95](https://itch.io/jam/godot-wild-jam-95). The Jam's theme was "Retro".

### AI
In June, the company I work for made a large, sweeping change to their software development strategy: all development was now intended to be AI-driven, or "agentic". Instead of parsing through a class to find a bug or reading documentation to figure out how to integrate a new API or, for that matter, reading or writing anything at all, developers were now asked to use AI to do all of this, and more. The company bought us [Cursor](https://cursor.com/) licenses, the size of stories ballooned, the pace of development sky-rocketed, and the quality of the software suffered (in my opinion).

I was bitter, as I think a lot of developers were (and still are). I got into software because I like the puzzle-solving aspect of it: "How _do_ I add this new feature without it breaking everything else?". While not as good at writing and maintaining code as humans, the machines are fast enough and good enough to make outsourcing the problem-solving to them economical, as long as someone is there to watch. Overnight, my job went from being a complex problem-solver to being a techno-babysitter.

I wanted a break. So, I decided to make a game with absolutely no AI, not even the Google Gemini AI Overview that tells you to [eat rocks](https://www.bbc.com/news/articles/cd11gzejgz4o). I used a service called [Kagi](https://kagi.com/), a premium search engine that, while having AI features, allows you to turn them off entirely. For now. 

All web searching done for this project was done with Kagi, with all AI features turned off. No AI was used at any point in development, and, to the best of my knowledge, the tools I used were minimally coded with AI. It's at best onerous and often impossible to verify how much AI was used to make something, but it is worth noting that open-source projects, like Godot, almost certainly have some percentage of AI-written code in them. Hell, last year, Satya Nadella said "Maybe 20-30% of the code that is inside of our repos today [...] are probably all written by software." ([YouTube link](https://youtu.be/FZ-RZ0dKO8o?t=2699)), meaning Windows itself almost certainly has AI-written code in it. Therefore, I can't say that no AI was used to create the software that I used to make this project, just that I did not use AI to make or learn anything for this project, nor did I use any tools that were heavily coded with AI.

After all that, I haven't even mentioned the thousand other scruples I have with the technology, and I won't, because this article isn't about AI. Let's talk about the damn game.

### The Jam
As I've said before, I love the [Godot Wild Jam](https://godotwildjam.com/). In February, they updated their rules to clarify their stance on generative AI: [It's still banned.](https://godotwildjam.com/news/godot-wild-jams-policy-on-generative-ai/) Absolutely based, as always. So, while itching to make a game, I always check if the next GWJ is coming up and, sure enough, [GWJ#95](https://itch.io/jam/godot-wild-jam-95) was just around the corner.

### The Theme
"Retro". Eh, I've seen worse themes. Retro- as a prefix is rather versatile: retrospective, retrograde, retro-futurism, retrofit, retroactive, etc. But, in gaming, it really only means one thing: "retro games". Now, what the hell even is a "retro game"? We were calling the SNES "retro" when the Xbox 360 came out, but now that the 360 is (quite significantly) older than the SNES was in 2005... is the 360 considered "retro"? Not really. Maybe in a technical sense it is, but when someone says they like "retro games", Halo 3 is probably not the first game most people would think of, despite it being nearly 20 years old.

That said, the theme is not "retro games", it's "retro". Despite that, most people, including myself, took it to mean "retro games", and that's... fine. I would say that the theme would have been just a touch more interesting if it was "Retro-", emphasizing its use as a prefix... but I don't know why I'm going on about all of this. It's a fine theme, and even if the theme was "retro games", it would still be a fine theme. There is a lot you can do with retro games, and people did do a lot!

### The Plan
My previous game, [ROGUE QUOTES](https://advance2112.github.io/blog/games/2026/01/18/ROGUE-QUOTES.html), scratched an itch that I had had for a while: to make something juicy, responsive and overall fun to interact with. I wanted to do something like that again; not in the sense of making something juicy, but rather focusing on an aspect of game development that I had an itch for. A few such "itches" were: to make a 3D game, to make a horror game, and to make a game that is more than meets the eye. The theme "Retro" made combining these ideas quite smooth, and within minutes I had a solid idea: a game that looks like a shitty Pong clone, but is really a surreal PS1-style 3D horror game set in a dilapidated arcade.

The initial plan was significantly more complex than the final game wound up being. The 3D gameplay would involve doing a few objectives to find a quarter to play your next game, and as you are doing this, the machine comes alive. You'd have to sneak around and avoid the monstrous Pong cabinet and subdue it by putting the quarter in it, then beating the game. My initial notes included the player character speaking the absolute banger of a line, "Damn, it's become sentient again." It's so camp, it's great, but, it didn't make it into the final game. Oh well.

### The Work
Many months ago, I had opened a browser tab to the homepage of [Blockbench](https://blockbench.net/), a 3D modelling software originally designed for creating Minecraft objects, but since has branched out to general low-poly 3D modelling. I don't remember where I heard about it, maybe from a YouTube short or something, not sure. Either way, it seemed a much easier software to learn than Blender, and was a perfect choice for my low-poly, PS1-style horror game.

I toyed around with Blockbench, learning its quirks as I created the initial "Dong" cabinet. I also made a covered cabinet asset, and imported both into Godot. I had a bit of trouble getting them to appear as expected, and tried out a number of different PSX shaders before finding ones that worked and had the intended effect ([dither](https://godotshaders.com/shader/ps1-post-processing/) and [jitter](https://godotshaders.com/shader/psx-drag-drop-shader/)). I grabbed a reasonably functional [1st person controller](https://github.com/Jeh3no/Godot-Advanced-State-Machine-First-Person-Controller/) to avoid making that myself.

I then worked on creating the game world, making some wall, floor, and ceiling tile assets in [Aseprite](https://aseprite.org/). As I was putting it together, I considered making the arcade an infinite, procedurally generated maze of covered cabinets, but decided that idea was a bit too lofty, instead just making it quite large.

I added sound effects, some scripting to make spooky things happen, and "the beast". It all kind of came together as I was making it. That initial script I wrote was used more as a vignette, like something that happened in the lore of this world, and what I was making was simply what came to me in the moment, inspired by that initial idea. It was very freeing, this stream-of-consciousness-style game development.

Once the main 3D section of the game was finished, I created the façade, the Pong clone part of the game. It took me like 4 hours, and that includes the weird CPU behavior. After that, I added some credits and a bit of polish, and that was that. All around, a pretty smooth development, even if the game wound up deviating from the initial design quite a bit.

<figure>
<img src="{{ '/assets/images/DongPongClone/dong-gameplay.gif' | relative_url }}" alt="A game of Dong, a game indistinguishable from Pong, ends, the screen flashes &quot;INSERT COIN&quot;, then goes black. After a pause, the camera is now looking at the black screen of an arcade cabinet. As the camera pans around, rows of covered cabinets are revealed. The art style is low-poly, and there is heavy dithering across the image.">
<figcaption>For your viewing pleasure, I cut out the lag spikes that plague the web version.</figcaption>
</figure>

### The Results
This game did not do well in the jam. And, for the first time while making a game for a jam with ratings, I absolutely could not care less. #148 overall, out of 251 entries. If I had to speculate on why the rating was so low, I think it's because subtlety does not do well in a game jam. Or, perhaps, my subtlety was too subtle. When making a game like this, inevitably there will be some percentage of people who don't see the reveal, don't get the payoff, and it seems like that percentage for this game was probably about 80% of people who played it. Several times I had to urge people to keep playing, hinting at how to reach the secret. I could have made it more obvious, I could have play-tested it. But I literally don't care... because I had so much fun making this game.

Anyway, even though I only played 18 entries, the games I did play were quite good. [B,Z,B,](https://fishwishdish.itch.io/bzb) was an incredibly engaging open-Well-type game ([Animal Well](https://store.steampowered.com/app/813230/ANIMAL_WELL/), that is) and its ranking of #73 overall is CRIMINAL. [Neljätris](https://amperscore.itch.io/neljatris) is basically Tetris X [Powder Game](https://dan-ball.jp/en/javagame/dust/), which sounds really stupid, and it is, but it's stupid fun. [Retrograde 95](https://johngabrieluk.itch.io/retrograde-95) was a deadly simple but incredibly charming little platformer where you can only move backwards, very fun to master the strange controls. And, of course, my favorite and, somehow, also the winner of the jam, [World Cup 2099](https://acartlidge.itch.io/world-cup-2099). It's basically PS2 gundam soccer and it fucking rules.

### The Lessons

1. 3D really isn't all that bad.

   I feel like I've been building up 3D development in my head a lot. I've dabbled with it before, but this is the first project I've released with a 3D element to it. It's really not that bad, just takes some getting used to. Most of the 2D nodes have a 3D counterpart, and using pre-made assets like the 1st person controller really helped keep things manageable. I want to do another 3D game.


1. I really, really need to stop thinking about what other people will think of my art.

   It's a creative killer, thinking about reception, unless you're actually really good at what you do and you believe as such. In any other case, thinking about how people will react to your art just leads to a spiral of giving into imaginary demands from people who don't exist. It was really nice to, for whatever reason, not have to deal with that this time around. I'm not sure how to tap in to this feeling at will, though.

### What's Next?
I wrote a long thing about my next steps, trying to justify everything, but the long and short of it is this: because of AI and where it seems to be headed, I need to exit professional software engineering. I can't just jump ship right away though, I have bills to pay. So, in the spring, I'm going back to school for mathematics, and I'm going to see where that path leads me. It's just one class, I'm not even signed up for a degree, it's incredibly low stakes. My hope is that I get back into it and question why I ever left.

As for game development, I suppose I may find time to make more games in the future, but the pace will probably be about on par with this past year (from time of writing in late November 2026): 2-3 games in 12 months. I'm happy with that.