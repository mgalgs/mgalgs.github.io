---
layout: post
title: "Another AI coding dev log (walking.win)"
tags: [ai, claude, walking-win]
permalink: /walking-win.html
---

<style>
.cc { font-family: 'PT Mono', 'Droid Sans Mono', monospace; font-size: 0.92em; line-height: 1.5; background: #0d1117; color: #c9d1d9; border: 1px solid #30363d; border-radius: 10px; padding: 1.2rem 1.4rem; margin: 1.5rem 0; }
.cc-bar { color: #8b949e; font-size: 0.85em; border-bottom: 1px solid #21262d; padding-bottom: .6rem; margin-bottom: .6rem; }
.cc-user { margin: .7rem 0 .7rem auto; max-width: 78%; background: #1c3a5e; color: #e6edf3; border-radius: 14px 14px 4px 14px; padding: .55rem .9rem; }
.cc-user::before { content: "mgalgs"; display: block; font-size: .72em; font-weight: bold; color: #9ecbff; letter-spacing: .08em; margin-bottom: .2rem; }
.cc-user p { margin: 0 0 .5rem 0; }
.cc-user p:last-child { margin-bottom: 0; }
.cc-agent { color: #6e7681; font-style: italic; font-size: .78em; margin: -.2rem 0 .9rem 22%; }
.cc-agent::before { content: "[ "; }
.cc-agent::after { content: " ]"; }
.cc-note { color: #8b949e; font-style: italic; font-size: 0.88em; margin: 1.4rem 8% 1rem; text-align: center; }
.cc-day { color: #d29922; font-size: .78em; font-weight: bold; letter-spacing: .1em; text-transform: uppercase; text-align: center; margin: 1.8rem 0 .8rem; }
.cc-day:first-of-type { margin-top: .4rem; }
.ww-row { display: flex; gap: .6rem; margin: 1rem 0; justify-content: center; }
.ww-row figure { flex: 1 1 0; margin: 0; max-width: 33%; }
.ww-row.two figure { max-width: 42%; }
.ww-row.one figure { max-width: 100%; }
.ww-row img { width: 100%; border-radius: 6px; border: 1px solid #30363d; display: block; image-rendering: pixelated; }
.ww-row figcaption { color: #8b949e; font-size: .78em; text-align: center; margin-top: .3rem; line-height: 1.3; }
.ww-dag { background: #0d1117; border: 1px solid #30363d; border-radius: 10px; padding: .6rem; margin: 1.5rem 0; }
.ww-dag svg { width: 100%; height: auto; display: block; }
@media (max-width: 767px) { .cc { padding: .8rem; } .cc-user { max-width: 92%; } .cc-note { margin: 1rem 0; } .ww-row { gap: .35rem; } }
</style>

Claude prompts, trimmed of plumbing (tmux panes, pushes, tokens), with screenshots of how the game looked along the way.

<div class="cc">
<div class="cc-bar">✻ walking.win · the prompts</div>

<div class="cc-day">Sat Dec 12 · the pitch</div>

<div class="cc-user"><p>new project: walking.win</p><p>concept: "competitive walking" game (inspired by video going viral recently from a girl walking around the subway in NYC narrating her different moves -- can you find it? she also did one in times square I think -- optimal lines and moves, funny "hardcore walking" jargon)</p><p>think duke nuke 'em pixel art. but not duke nuke 'em color scheme/style, just the pixel art generation. Maybe somewhat modernized somehow.</p><p>maybe a third person view as you walk forward through downtown New York or other cities</p><p>Should be MMO, real-time (websockets?) player locations so you can see other people walking around</p></div>

<div class="cc-user"><p>mobile first</p></div>
<div class="cc-user"><p>people will mostly play from their iphones</p></div>
<div class="cc-agent">Noted: mobile first, which reshapes the controls, renderer budget and layout.</div>

<div class="cc-user"><p>Now that you have my full request, arrange a bake-off between:</p><p>- claude (opus 5.5)<br>- codex (gpt 6.3 astra)<br>- agy (neon)</p><p>Final result of each one should deploy to walking.win/{claude,codex,agy} and I'll drive each one.</p><p>These are expected to be extremely long-running tasks. The implementers need to understand the level of quality we're expecting. Although it's a nostalgic, retro style, it should be a modern, fast, rich and responsive game. Music generated via musicbox.</p><p>Should we create an art kit to hand-off to each agent? I think I need to give feedback on the art style at the very least, probably need mocks. Maybe each of the candidates should generate mocks too? And I'll pick blind?</p></div>
<div class="cc-agent">Staged it: one repo per entry, blind codenames, three questions back.</div>

<div class="cc-user"><p>actually ship each one to a blind named url, not by harness name, to keep eval blind</p></div>
<div class="cc-agent">First style round done in 44 minutes; mocks held until all three finish.</div>

</div>

## The bake-off

Three agents each built the whole game from the same brief, in their own repos, under blind codenames: **pigeon**, **pretzel** and **hydrant**. A fourth agent ran the show. It wrote the handoffs, relayed mgalgs's feedback word for word to all three, deployed every round at the same moment so timing gave nothing away, and never touched an entry's code. mgalgs judged by codename only, and still doesn't know which agent is which.

The twist came in round two. Instead of picking a winner, mgalgs asked for the parts they liked best from each. So every entry got the other two repos in full and built the synthesis. Only after that did it narrow to one game.

<div class="ww-dag">
<svg viewBox="0 0 640 1030" role="img" aria-labelledby="dagt dagd" font-family="'PT Mono', 'Droid Sans Mono', monospace">
<title id="dagt">How walking.win was built</title>
<desc id="dagd">A pitch becomes a brief for three agents, pigeon, pretzel and hydrant, who each build a style round, a playable slice and a synthesis, with mgalgs's picks between rounds. The synthesis narrows to one game, which grows through two parallel rounds, a verify round and then one round at a time.</desc>
<defs>
<marker id="ah" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0 L8 4 L0 8 z" fill="#6e7681"/></marker>
<g id="pg"><circle r="11" fill="#58a6ff"/></g>
<g id="pz"><rect x="-10" y="-10" width="20" height="20" fill="#f0883e"/></g>
<g id="hy"><path d="M0 -12 L12 9 L-12 9 z" fill="#db61a2"/></g>
</defs>
<g stroke="#6e7681" stroke-width="1.6" fill="none">
<!-- pitch -> brief -->
<path d="M390 50 V 79" marker-end="url(#ah)"/>
<!-- brief -> M0 -->
<path d="M390 115 L240 151" marker-end="url(#ah)"/><path d="M390 115 V 150" marker-end="url(#ah)"/><path d="M390 115 L540 151" marker-end="url(#ah)"/>
<!-- M0 -> pick -->
<path d="M240 178 L380 219" marker-end="url(#ah)"/><path d="M390 178 V 219"/><path d="M540 178 L400 219" marker-end="url(#ah)"/>
<!-- pick -> M1 -->
<path d="M390 255 L240 291" marker-end="url(#ah)"/><path d="M390 255 V 290" marker-end="url(#ah)"/><path d="M390 255 L540 291" marker-end="url(#ah)"/>
<!-- M1 -> feedback -->
<path d="M240 318 L380 359" marker-end="url(#ah)"/><path d="M390 318 V 359"/><path d="M540 318 L400 359" marker-end="url(#ah)"/>
<!-- feedback -> M2 -->
<path d="M390 395 L240 431" marker-end="url(#ah)"/><path d="M390 395 V 430" marker-end="url(#ah)"/><path d="M390 395 L540 431" marker-end="url(#ah)"/>
<!-- M2 -> pick one -->
<path d="M240 458 L380 499" marker-end="url(#ah)"/><path d="M390 458 V 499"/><path d="M540 458 L400 499" marker-end="url(#ah)"/>
<!-- pick one -> one game -->
<path d="M390 535 V 567" marker-end="url(#ah)"/>
<!-- one game -> G1 fork -->
<path d="M390 603 L300 641" marker-end="url(#ah)"/><path d="M390 603 L480 641" marker-end="url(#ah)"/>
<!-- G1 -> verify -->
<path d="M300 667 L384 707" marker-end="url(#ah)"/><path d="M480 667 L396 707" marker-end="url(#ah)"/>
<!-- verify -> chain -->
<path d="M390 743 V 990"/>
</g>
<!-- M2: each entry reads the other two -->
<g stroke="#8b949e" stroke-width="1.3" fill="none" stroke-dasharray="4 4">
<path d="M252 436 Q 315 410 378 436"/><path d="M402 436 Q 465 410 528 436"/><path d="M250 456 Q 390 505 530 456"/>
</g>
<g font-size="12" fill="#8b949e">
<text x="12" y="170">M0</text><text x="12" y="185">style mocks</text>
<text x="12" y="310">M1</text><text x="12" y="325">playable slice</text>
<text x="12" y="450">M2</text><text x="12" y="465">synthesis</text><text x="12" y="480" font-style="italic">(each reads the</text><text x="12" y="494" font-style="italic">other two repos)</text>
<text x="12" y="660">G1</text><text x="12" y="675">split by file</text>
<text x="12" y="800">then one</text><text x="12" y="815">round at a time</text>
</g>
<!-- boxes: blue = mgalgs's call; grey = the orchestrator -->
<g font-size="13">
<rect x="170" y="14" width="440" height="36" rx="8" fill="#1c3a5e"/><text x="182" y="37" fill="#9ecbff" font-weight="bold" font-size="11">mgalgs</text><text x="236" y="37" fill="#e6edf3">Pitch: competitive walking, NYC, pixel art</text>
<rect x="170" y="79" width="440" height="36" rx="8" fill="#21262d" stroke="#30363d"/><text x="182" y="102" fill="#c9d1d9">Same brief, three agents, blind codenames</text>
<rect x="170" y="219" width="440" height="36" rx="8" fill="#1c3a5e"/><text x="182" y="242" fill="#9ecbff" font-weight="bold" font-size="11">mgalgs</text><text x="236" y="242" fill="#e6edf3">pigeon's look, hydrant's pixel density</text>
<rect x="170" y="359" width="440" height="36" rx="8" fill="#1c3a5e"/><text x="182" y="382" fill="#9ecbff" font-weight="bold" font-size="11">mgalgs</text><text x="236" y="382" fill="#e6edf3">"Boring." Flicks. Take the best of each</text>
<rect x="170" y="499" width="440" height="36" rx="8" fill="#1c3a5e"/><text x="182" y="522" fill="#9ecbff" font-weight="bold" font-size="11">mgalgs</text><text x="236" y="522" fill="#e6edf3">Played all three: carry on from pretzel</text>
<rect x="170" y="567" width="440" height="36" rx="8" fill="#21262d" stroke="#30363d"/><text x="182" y="590" fill="#c9d1d9">One game: walking.win, fresh history</text>
<rect x="170" y="707" width="440" height="36" rx="8" fill="#21262d" stroke="#30363d"/><text x="182" y="730" fill="#c9d1d9">Verify round on the merge, then live</text>
</g>
<!-- entries -->
<g font-size="12">
<use href="#pg" x="240" y="165"/><text x="256" y="169" fill="#58a6ff">pigeon</text>
<use href="#pz" x="390" y="165"/><text x="406" y="169" fill="#f0883e">pretzel</text>
<use href="#hy" x="540" y="165"/><text x="556" y="169" fill="#db61a2">hydrant</text>
<use href="#pg" x="240" y="305"/><text x="256" y="309" fill="#58a6ff">pigeon</text>
<use href="#pz" x="390" y="305"/><text x="406" y="309" fill="#f0883e">pretzel</text>
<use href="#hy" x="540" y="305"/><text x="556" y="309" fill="#db61a2">hydrant</text>
<use href="#pg" x="240" y="445"/><text x="256" y="449" fill="#58a6ff">pigeon</text>
<use href="#pz" x="390" y="445"/><text x="406" y="449" fill="#f0883e">pretzel</text>
<use href="#hy" x="540" y="445"/><text x="556" y="449" fill="#db61a2">hydrant</text>
<rect x="290" y="645" width="20" height="20" rx="4" fill="#8b949e"/><text x="194" y="660" fill="#c9d1d9">music</text>
<rect x="470" y="645" width="20" height="20" rx="4" fill="#8b949e"/><text x="498" y="660" fill="#c9d1d9">free movement</text>
</g>
<!-- the chain -->
<g font-size="12" fill="#c9d1d9">
<circle cx="390" cy="790" r="6" fill="#c9d1d9"/><text x="406" y="794">16 moves; no camera bob</text>
<circle cx="390" cy="830" r="6" fill="#c9d1d9"/><text x="406" y="834">layout; a bigger walker</text>
<circle cx="390" cy="870" r="6" fill="#c9d1d9"/><text x="406" y="874">chiller music; far less sound</text>
<circle cx="390" cy="910" r="6" fill="#c9d1d9"/><text x="406" y="914">1995 map ∥ open-map spike</text>
<circle cx="390" cy="950" r="6" fill="#c9d1d9"/><text x="406" y="954">paper route; special meter</text>
<circle cx="390" cy="1000" r="7" fill="none" stroke="#d29922" stroke-width="2" stroke-dasharray="3 3"/><text x="406" y="1004" fill="#d29922">next: open-world Walk</text>
</g>
</svg>
</div>

<div class="cc">
<div class="cc-bar">✻ round M0 · style</div>

<div class="ww-row">
<figure><img src="/images/walking-win-m0-pigeon.jpg" alt="pigeon's style mock: a sunny Midtown sidewalk"><figcaption>pigeon's mock</figcaption></figure>
<figure><img src="/images/walking-win-m0-hydrant.jpg" alt="hydrant's style mock: golden-hour avenue"><figcaption>hydrant's mock</figcaption></figure>
<figure><img src="/images/walking-win-m0-pretzel.jpg" alt="pretzel's style mock: a sidewalk with a broadcast-style HUD"><figcaption>pretzel's mock</figcaption></figure>
</div>
<div class="ww-row one"><figure style="max-width:33%"><img src="/images/walking-win-m0-hydrant-browser.jpg" alt="hydrant's own code rendering its style"><figcaption>…and what hydrant's code actually drew</figcaption></figure></div>

<div class="cc-day">Sat Dec 19</div>

<div class="cc-user"><p>is there a comparison page or something? I'm not sure where to look</p></div>
<div class="cc-agent">Built one page comparing all three style rounds side by side.</div>
<div class="cc-user"><p>I'm liking pigeon the most for now! I did like the "hydrant" style mocks quite a bit (roughly the same as I liked the pigeon mocks), but the actual browser rendered version of hydrant looked quite bad. Maybe pigeon's style and direction but with hydrant's higher pixel resolution?</p></div>
<div class="cc-agent">Merged the pick into one shared art direction; all three slices launched.</div>
<div class="cc-user"><p>One more critical requirement I forgot to mention: in-app vibecoding. Basically users should be able to open a chat prompt at any point in the game and submit feedback along with a screenshot that they can annotate. The whole idea for this game is my friend's. [My friend] will be providing feedback and iterating on the game via the in-app vibecoding.</p></div>
<div class="cc-agent">Sent a research agent to study three earlier projects' request tools.</div>
<div class="cc-user"><p>auto-deploy per-user rate limit of 20 feature requests per day</p></div>
<div class="cc-agent">Suggested requests per day with hard caps behind it; tokens don't compare.</div>
<div class="cc-user"><p>time cap of 90 minutes</p></div>
<div class="cc-agent">Research back: the earlier projects cover every piece the request tool needs.</div>
<div class="cc-user"><p>music should probably be shared between them. Do we have a plan for music in place already?</p></div>
<div class="cc-agent">One slice still building; four open questions, including the music brief.</div>
<div class="cc-user"><p>basically a 90's era computer game sound, but with modern sounds inspired by lo-fi, hip-hop, new wave country, etc.</p></div>
<div class="cc-agent">Asked the music lane about its pipeline and the styles it's tried.</div>

<div class="cc-note">A music agent wrote 20-odd songs on a home GPU, and mgalgs went through them.</div>

<div class="cc-user"><p>T1-1 is pretty decent! but wrong sound. can you make it more chip-tune-ey?</p></div>
<div class="cc-agent">Planned three chiptune versions of T1-1: same melody, key and tempo.</div>
<div class="cc-user"><p>btw I just mean the instruments, the tune and everything is great. just the sound pack</p></div>
<div class="cc-agent">Started a sandboxed run to re-voice T1-1 on chip instruments.</div>
<div class="cc-user"><p>Make S1-1 and probably S1-2 chiptune instruments and they're in!</p></div>
<div class="cc-agent">Added both to the re-voicing run already going.</div>
<div class="cc-user"><p>Love the track titles btw. Show them somewhere (brief pill with "now playing" when the track changes. Radio playlist somewhere for skipping around)</p></div>
<div class="cc-agent">Recorded; each entry builds its own now-playing pill and radio.</div>
<div class="cc-user"><p>Neither S2</p></div>
<div class="cc-agent">Passed on both takes of “Walk Signal Twang”.</div>
<div class="cc-user"><p>Neither S3</p></div>
<div class="cc-agent">Passed on “Yellow Cab Boom-Bap”.</div>
<div class="cc-user"><p>Neither U1</p></div>
<div class="cc-agent">Passed on “Express Track Train-Beat”.</div>
<div class="cc-user"><p>Neither U2</p></div>
<div class="cc-agent">Passed on “Uptown Platform Echo”; the subway loop has no pick yet.</div>
<div class="cc-user"><p>How's the actual game coming?</p></div>
<div class="cc-agent">The in-app request runner is built and merged; deploying it needs answers.</div>
</div>

<div class="cc">
<div class="cc-bar">✻ round M1 · a playable slice</div>

<div class="ww-row">
<figure><img src="/images/walking-win-m1-pigeon.jpg" alt="pigeon's playable slice"><figcaption>pigeon</figcaption></figure>
<figure><img src="/images/walking-win-m1-hydrant.jpg" alt="hydrant's playable slice"><figcaption>hydrant</figcaption></figure>
<figure><img src="/images/walking-win-m1-pretzel.jpg" alt="pretzel's playable slice"><figcaption>pretzel</figcaption></figure>
</div>

<div class="cc-user"><p>Links again please I tried the first one and gameplay was boring</p></div>
<div class="cc-agent">Links to all three slices, the side-by-side page and the music.</div>
<div class="cc-user"><p>I like the pigeon artwork, the hydrant intro screen and actual gameplay dynamics, the extras from pretzel like bird scatter and "head on pass!" which is a funny name. Making it fun is not a matter of expanding the narrative content and story or missions. Those are all great, but it should stand on its own by gameplay alone. The gameplay dynamics should be satisfying and fun. In terms of dynamics, the simple left right control is not fun. And it's not satisfying at all to dodge people, it's kind of tedious and annoying. I'm thinking more of a quick flick and swipe to trigger a roll, dodge, sidestep, etc. Forward, back, side to side, just flicking. Should be easy to chain together amazing sequences and dodge between people like crazy. It's too difficult and getting it right has almost no payoff.</p></div>
<div class="cc-agent">Launched round M2 for all three: flick controls, chaining, payoff.</div>
<div class="cc-user"><p>My feedback above was with the understanding that you would synthesize the three solutions into one by taking those things I liked from each and combining them</p></div>
<div class="cc-user"><p>Can you have all three do the synthesis with the above feedback? They'll get each other's branches in full</p></div>
<div class="cc-agent">All three now synthesize, each with read-only copies of all three repos.</div>
<div class="cc-user"><p>That video was the original inspiration for the game.</p></div>
<div class="cc-agent">Sent all three the full clip: video, frames, captions and a contact sheet.</div>
<div class="cc-user"><p>Whoa the Sunrise Crosswalk chip versions are all bad. They didn't preserve the actual melody and they're grating</p></div>
<div class="cc-agent">Shelved the re-voicing; wrote prompts for brand-new chip-native tracks.</div>
<div class="cc-user"><p>can you make it a playlist? kinda annoying to have to pause each one before playing the next.</p></div>
<div class="cc-agent">All three syntheses live, deployed together; a side-by-side page posted.</div>
<div class="cc-user"><p>[A friend] is a musician and will want to do music generation. And maybe some music based gameplay like adding more tracks to the song each time you add to your combo by some factor</p></div>
<div class="cc-agent">Building the one game from pretzel's synthesis; music that builds with the combo.</div>
</div>

<div class="cc">
<div class="cc-bar">✻ round M2 · each entry's synthesis of all three</div>

<div class="ww-row">
<figure><img src="/images/walking-win-m2-pigeon.jpg" alt="pigeon's synthesis: a head-on pass callout"><figcaption>pigeon</figcaption></figure>
<figure><img src="/images/walking-win-m2-hydrant.jpg" alt="hydrant's synthesis: a x27 chain"><figcaption>hydrant</figcaption></figure>
<figure><img src="/images/walking-win-m2-pretzel.jpg" alt="pretzel's synthesis: split the traffic, x12"><figcaption>pretzel</figcaption></figure>
</div>

<div class="cc-note">mgalgs played all three on a phone, narrating along the way. From here on there's one game, carried on from pretzel's synthesis, at walking.win.</div>
</div>

<div class="cc">
<div class="cc-bar">✻ one game · making it feel good</div>

<div class="ww-row one"><figure style="max-width:33%"><img src="/images/walking-win-g1.jpg" alt="The first single build: a shoulder tuck mid-flight"><figcaption>the first single build</figcaption></figure></div>

<div class="cc-day">Sun Dec 20</div>

<div class="cc-user"><p>Remove camera shake. Nauseating</p></div>
<div class="cc-agent">Removed shake on contact, on the start slam and on stumbles; live.</div>
<div class="cc-user"><p>I meant the bounce on every footstep. It's still there. Also I can't see my character because that's right where my thumb goes. And the text banners cover my character too</p></div>
<div class="cc-agent">Footstep bounce gone and live; saved “no shake, no bob” as a rule.</div>
<div class="cc-user"><p>Why is there still only one move.. Character needs at least 10 different moves that the game uses based on the specific gap being shot and direction of motion. And character needs to be able to move forward and back. Not speed up and slow down, jump forward and back while the camera keeps going at the same speed</p></div>
<div class="cc-user"><p>It's also still too difficult. Too many collisions. Goal is for the game to make you feel cool and slick navigating the crowds with ease and style, not stressed over bumping in to people. Collisions should be possible but somewhat rare</p></div>
<div class="cc-agent">Made rare collisions a measured target for the next round.</div>
<div class="cc-user"><p>Yeah basically any flick in roughly the right direction should result in dodging traffic. Only collide if you don't try anything at all. If the user tries to dodge, they dodge.</p></div>
<div class="cc-user"><p>Any flick in any direction</p></div>
<div class="cc-agent">Fixed rule: any flick, any direction, near someone gives a clean dodge.</div>
<div class="cc-user"><p>Make some funny moves like a little hop and tuck, some hop scotch type stuff, and some Newsies slide along the ground and pop up type moves. The more esoteric and fancy moves should be more rare than simple twists and bursts of speed. Need people walking your same direction and the ability to "draft" behind them (or whatever that racing term is)</p></div>
<div class="cc-agent">Layout round half an hour in; the moves round follows it.</div>
<div class="cc-user"><p>Cool moves more likely to trigger as you build up combos. Just swiping around like crazy should basically result in a rad sequence of unbelievably cool and moves</p></div>
<div class="cc-agent">New layout live: the camera higher and further back over the walker.</div>
<div class="cc-user"><p>Camera is still bobbing around as you walk</p></div>
<div class="cc-user"><p>Where's the in app vibecoding? Make it unrestricted for now</p></div>
<div class="cc-agent">Built but never deployed; wiring it up to the one game.</div>
<div class="cc-user"><p>Camera is still bobbing up and down</p></div>
<div class="cc-user"><p>Give a condensed table of all of my recent requests (from today) and their status. Seems like nothing has shipped</p></div>
<div class="cc-agent">A table of the day's asks: all live except in-app requests.</div>
<div class="cc-user"><p>It's also glitching/hanging every few seconds</p></div>
<div class="cc-user"><p>Whole game freezes</p></div>
<div class="cc-agent">Started a round to reproduce the freeze at phone speed and fix it.</div>
<div class="cc-user"><p>In app requests should be a slightly more prominent button available anywhere (clicking pauses the game)</p></div>
<div class="cc-agent">Bigger yellow request button live; showing it everywhere waits on the freeze fix.</div>
<div class="cc-user"><p>If we get more than 20 in app vibecoding requests within a day suspend the feature until I can look. Also have a code safety cop persona review all incoming requests and reject them if they seem blatantly unsafe</p></div>
<div class="cc-user"><p>For perspective and framing refer to the original inspiration video I shared yesterday</p></div>
<div class="cc-agent">Reframing the walker like the clip; re-checking the freezes first.</div>

<div class="ww-row">
<figure><img src="/images/walking-win-layout.png" alt="Sixteen moves and a crowd, the walker small in the frame"><figcaption>16 moves, still far away</figcaption></figure>
<figure><img src="/images/walking-win-closer-before.png" alt="Before: the walker small, mid-frame"><figcaption>before the camera move</figcaption></figure>
<figure><img src="/images/walking-win-closer-after.png" alt="After: chest-high camera over the walker's shoulder"><figcaption>after: chest-high, like the video</figcaption></figure>
</div>

<div class="cc-user"><p>the black "arrows move ..." card isn't vertically centered</p></div>
<div class="cc-user"><p>where's the change request button? I can't find it</p></div>
<div class="cc-agent">Hidden during runs for now; the round in flight shows it everywhere.</div>
<div class="cc-user"><p>walking velocity is a little fast... slow it down by 30%?</p></div>
<div class="cc-user"><p>character should be able to come back further. all the way back to here</p></div>
<div class="cc-agent">The closer round: a bigger walker framed like the clip, further back.</div>
<div class="cc-user"><p>to make gameplay funner, might be fun to have sequences that show up on screen that if you match them you do an amazing sequence of moves to get around people. … some sequence of moves, like "-&gt; -&gt; ^ v &lt;-" (right right up down left). If you hit the sequence perfectly you flow through the crowd with an amazing sequence of moves.</p></div>
<div class="cc-agent">Handed the idea to the next session, to plan after the closer round.</div>
<div class="cc-user"><p>push, always push the repos for this project, you don't need to wait for me to tell you to push in this project</p></div>
<div class="cc-agent">Pushed all four repos; saved “always push” as a standing rule.</div>
<div class="cc-user"><p>most of the new songs aren't quite doing it for me. They're pretty good, just not for this game. Want slightly chiller vibes. (I like when they have a catchy hook)</p></div>
<div class="cc-agent">Kept the four picks; queued chiller takes with stronger hooks.</div>
<div class="cc-user"><p>some of these are quite good! Love the "musical narrative" directives (call/response, etc). What are some more music composition patterns that we can refer to for future compositions?</p></div>
<div class="cc-agent">Added the picks to the game; wrote up a music-patterns doc.</div>
</div>

<div class="cc">
<div class="cc-bar">✻ more levels</div>

<div class="cc-day">Mon Dec 21</div>

<div class="cc-user"><p>Remove background static noise. Actually drastic reduction in sound effects. It's overstimulating right now</p></div>
<div class="cc-user"><p>Let's get some of that new music rotated in</p></div>
<div class="cc-user"><p>Your picks</p></div>
<div class="cc-user"><p>Need more levels</p></div>
<div class="cc-user"><p>Ability to go onto the street perhaps. Explore the city</p></div>
<div class="cc-user"><p>Levels become open maps to explore. Cool tricks over cars like super smooth and clean gainer with a grab or whatever looks coolest</p></div>
<div class="cc-user"><p>Disneyland level. Accurate map</p></div>
<div class="cc-agent">Sound cut drastically and the new music rotated in; both live.</div>
<div class="cc-user"><p>Providence Utah in the 90s. Use public map data where available. Where not available, infer based on available data and trends of the time in that location. How about you're a kid on roller blades delivering newspapers.</p></div>
<div class="cc-agent">Research agent pulling OpenStreetMap, state GIS and 1990s aerials for Providence.</div>
<div class="cc-user"><p>Afternoon route after school</p></div>
<div class="cc-agent">Afternoon light into golden hour; the clock is sundown before dinner.</div>
<div class="cc-user"><p>Smooth turn is fine. Just don't bounce the camera with blade steps</p></div>
<div class="cc-agent">Smooth turns at corners, never a bounce; saved as a rule.</div>
<div class="cc-user"><p>Chuck it anywhere on the driveway. More points for getting it in the sweet spot nearest where the driveway connects to the front porch sidewalk usually or equivalent such spot for each house</p></div>
<div class="cc-agent">Paper route live: tap a driveway to throw; the sweet spot scores 250.</div>

<div class="ww-row two">
<figure><img src="/images/walking-win-paper-start.png" alt="The paper route at the start of the real 1995 street"><figcaption>the 1995 street, from public map data</figcaption></figure>
<figure><img src="/images/walking-win-paper-sweet.png" alt="A paper in the sweet spot, +250"><figcaption>a paper in the sweet spot</figcaption></figure>
</div>

<div class="cc-user"><p>Let's drop the music change/layering as you get combo sequences. Just leave the music alone. Maybe charge up a special meter that unlocks gainers and flips jumping over people</p></div>
<div class="cc-agent">Started an NYC round: steady music, plus a special meter for flips.</div>
<div class="cc-user"><p>paper route isn't great. I couldn't figure out how to steer or slow down. Is it not re-using the same engine as walking? it looks and feels different... I imagined it as being just another walking "level" but with a few extra dynamics (throwing papes, ability to explore the world freely rather than being stuck in a single lane)</p></div>
<div class="cc-agent">Owned it: a separate engine; proposed rebuilding on the Walk engine.</div>
<div class="cc-user"><p>and the title screen "Press Enter" button should become "Walk" with another button beneath that called "Paper Route". The Paper Route button should be <em>slightly</em> de-emphasized stylistically from Walk ("Walk" is still the main mode) but should be a very close secondary looking button</p></div>
<div class="cc-agent">Walk and Paper Route buttons live, Paper Route a paler peach.</div>
<div class="cc-user"><p>I think I'd prefer being able to go anywhere. Does the walking engine need a lot of work to support that? kid on rollerblades. want a real brake. slowing down by pulling back, with the ability to pull all the way back to stopped. push forward to speed up. swipe left/right to turn</p></div>
<div class="cc-agent">Asked: rewrite the Walk engine, or match Walk's feel on the other one?</div>
<div class="cc-user"><p>and desktop version needs something on the sides... Just anything, even placeholder imagery</p></div>
<div class="cc-agent">A dimmed skyline on the desktop sides; live.</div>

<div class="ww-row two">
<figure><img src="/images/walking-win-title-now.png" alt="The title screen with a Walk button and a Paper Route button"><figcaption>Walk, and Paper Route just under it</figcaption></figure>
</div>
<div class="ww-row one"><figure><img src="/images/walking-win-desktop-now.jpg" alt="The desktop layout with the skyline on the sides"><figcaption>desktop, with something on the sides</figcaption></figure></div>

<div class="cc-user"><p>After all, we were planning more open world exploration possibilities in Walk anyway. … I'm actually pretty interested in how Walk would work with a more open world. The artwork and vibe is coming along nicely, would be great to expand the engine to the world!</p></div>
<div class="cc-user"><p>but you seem a bit daunted by the task?</p></div>
<div class="cc-agent">Not daunted: ray casters do open maps; the care is keeping NYC intact.</div>
<div class="cc-user"><p>btw, my friend said:</p><p>&gt; I friggin' love it<br>&gt; Visuals are gorgeous<br>&gt; Made in 10 minutes with two prompts?</p><p>on that last point, can you help me provide a more accurate characterization of the number of prompts and estimate of time I've personally spent on this?</p></div>
<div class="cc-agent">Counted: about 120 prompts and 5 to 9 hours over nine days.</div>
<div class="cc-user"><p>actually maybe we can prepare a blog post …</p></div>
<div class="cc-agent">Drafted this post.</div>

<div class="cc-agent">The special meter landed: fill it with clean passes, then flip over people for six seconds.</div>

<div class="ww-row two">
<figure><img src="/images/walking-win-gainer.png" alt="The walker upside down at the top of a gainer over a commuter"><figcaption>a gainer, grabbed at the top</figcaption></figure>
<figure><img src="/images/walking-win-frontflip.png" alt="The walker mid front flip over a commuter in a suit"><figcaption>then a front flip; they take turns</figcaption></figure>
</div>

<div class="cc-note">You are here. Next up: the Walk engine goes open-world.</div>
</div>
