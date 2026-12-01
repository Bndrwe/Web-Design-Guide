# Make a site worth exploring

Here are some sites I made. Click any of them to watch the full video.

**Haskap**, a landing page you scroll through

[![Scrolling through a dark landing page](media/scroll-preview.webp)](media/scroll-site.mp4)

**My portfolio**, a room you click around in

[![Clicking around a toon-shaded room at night](media/room-preview.webp)](media/room-site.mp4)

**HeyTea**, a remake of a drink shop site

[![Switching drinks and opening the order panel on a drink shop site](media/heytea-preview.webp)](media/heytea.mp4)

## 1. Visualize it first

Before you open any tool, picture the site. What's the first thing someone sees, and how should it make them feel?

- Collect references from sites, games, films and photos you like. Screenshot everything, then look for what they have in common.
- Choose a style. Toon-shaded, photoreal, flat and minimal, hand-drawn: pick one main style that fits the feeling. A second style can add texture if you keep it small, like ASCII art in the background or on a few details. Use one main look and one accent.
- Make a few mood images with an image model, or sketch on paper. They don't need to be good. They just need to show the feeling.
- Decide what someone sees and feels in the first second. If that moment is weak, a lot of people won't stay for the rest.
- Figure out what you'll need before you build and make a list of those items. That might be images, Blender models, video clips, fonts, icons.

## 2. Build it around one thing

A drink, a night sky, a room. Pick the one thing that carries the site and let everything else support it. When every section has its own idea, nothing stands out.

The site should be intuitive. People should know where to go without being told.

## 3. Decide how people move

**Scroll** works like a story. Each section follows the last, and the page can change as you go, with text fading in and the background shifting behind it. It's good when you have something to explain in order.

**Click** works like a game. People see everything at once and open things in any order. It's good when you want people to poke around.

Pick one way to move and commit to it.

## 4. Rough it out, then style it

Start with gray boxes, whether that's a page layout or a 3D blockout. Get the order, the spacing and what's on screen right before you add any detail. Most of what feels wrong early on is layout.

Then choose one look and keep everything in it, with the same colors, fonts and spacing throughout. A site feels designed when nothing breaks its rules.

## 5. Make the motion smooth

Run at 60 fps or don't animate. Ease every move in and out, and make each transition end exactly where the next one starts so you never see the cut.

Use tools like [animejs](https://animejs.com/) to help you with animations. 

Small motion goes a long way. Something drifting in the background or a hover that lifts a card a little makes a page feel alive, and it holds up better than a big animation that plays once.

## 6. Make every action answer

Hovering, clicking and scrolling should all get an instant response. If nothing happens for half a second, people assume it's broken.

Add small rewards for people who poke around, like something that moves when you click it. And always give them a way back, with Esc, a back button or a close icon.

## 7. Keep the words big and few

Use real text instead of text baked into images, so it stays sharp and searchable. Use big, bold type and short copy, and pair one expressive font with one plain one.

Let the design do most of the talking. If a section needs a long paragraph to explain itself, rethink the section.

## 8. Test it on a phone, then cut

Some people will see it on a phone first. Design the phone layout on its own instead of squeezing the desktop one, and show something right away while the heavy files load.

Then hand it to a friend and watch them use it without saying anything. Wherever they hesitate is where it's confusing. Cut anything that feels too complex or looks AI-made, even if it took you hours.

## Skills

The [`skills`](skills) folder has Claude skills that walk you through this guide: [`site-concept`](skills/site-concept/SKILL.md) for steps 1 to 3, [`site-build`](skills/site-build/SKILL.md) for 4 to 7 and [`site-review`](skills/site-review/SKILL.md) for 8. Copy them into `.claude/skills/` in your project.

## Working with Claude

Use Claude to help you build it, but the creative part is still on you. It can write the code and run the renders. The idea, the feeling and knowing when something's off have to come from you.

Don't be a lazy bum.

---

Andrew Zhao | [my site](https://zhaoandrew.me)
