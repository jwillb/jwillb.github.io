---
title: Linux and Server Administration
excerpt: Some information about my servers, and the ways I use Linux.
collection: projects
order: 40
---

My Linux servers and self-hosted services, running since 2017.

This project doesn't really fit the time frame of a normal project. For starters, it's been a part of my life since 2017. It also isn't ending anytime soon, probably ever. Because of this, I won't go over the timeline from start to end like I normally would. Instead, I'll detail a few of my favourite parts.
## Basics
### Linux
With the exception of my first ever Network Attached Storage server (It ran FreeBSD), all of my servers run Linux. I was first exposed to Linux when my parents got me a Raspberry Pi 3 in 6th grade. Instantly, I was hooked. I did a presentation on it that year for my class, and I began experimenting with it more and more. Currently, I daily-drive Linux on every device that I use (assuming that Android counts as Linux). Since even Microsoft uses Linux to run their cloud-hosting platform Azure, I probably don't need to espouse the benefits of Linux for hosting servers. In terms of daily use, I like Linux because it is a lot lighter compared to Windows, and its open source nature leads to greater privacy for the end user. I also enjoy the customisability of it. I don't play many video games these days, but game compatibility is now quite good thanks to Valve. Software compatibility is generally only an issue if you play multiplayer games with invasive anticheat, or use software from certain companies like Adobe.
### Docker
I have been using Docker since 2019 and it is the backbone of all the servers that I have run since. Docker is *containerization* software. Put simply, it isolates apps from the system they're running on. This allows them to be managed without me having to install any of their dependencies, or manage conflicts with other software. It also increases security somewhat; if an app I was running had weak security and was taken over, the attacker would first have to escape the container before doing any real damage (It should be noted that Docker alone is not a sufficient firewall, but an added step of security). It also provides a convenient way of specifying how you want your containers to run (called Docker Compose) and a repository that stores a whole bunch of different images.
### Caddy
I use Caddy to reverse proxy nearly all of my services to my domain, jwillb.net. Caddy makes things really simple because all you need to do is add a line or two to the Caddyfile (The file that dictates how Caddy behaves) to add a domain. It even manages HTTPS by itself! As an example, you could do a quick reverse proxy from example.jwillb.net to the port 3000 on your local machine like this: `reverse_proxy example.jwillb.net {127.0.0.1:3000}`. This is much simpler than the GUI-based NginX Proxy Manager, which I was running previously.
## Services
### Jellyfin
This is probably the most well-used software on any of my servers. Jellyfin is a free and open source media server. What this allows somebody to do is provide a nice interface for browsing your media collection, which can be movies, TV shows, music, or even home videos. My family and I use this to watch Blu-Ray movies and TV that we find at thrift stores because it provides a convenient way to watch your media on any device that supports it, and you don't have to be tech-savvy. I deploy it using their official Docker container. Docker does make it slightly harder to set up hardware transcoding on Nvidia GPUs, but it's worth the hassle. I host this on my local server because media takes up storage and local streaming is a lot faster than streaming from a VPS.
### Vikunja
Easily the most important service I am currently running. It's a to-do list/reminder app with tons of features that suits my needs and helps me remember that I have stuff to do.
### Vaultwarden
Vaultwarden is a server for the Bitwarden password manager rewritten in Rust. It is also a lot simpler to set up. It doesn't do much by itself, but it becomes an amazing password manager when combined with the Bitwarden apps/browser extensions.
### Joplin
Joplin is similar to Vaultwarden in that it's just a server, but it shines when combined with its companion app. I run the sync server on my VPS and I use their desktop app to take notes for school and other stuff.

## A big change: Hermes!
One day, on a whim, I decided that I wanted to use LLMs to manage my server. At the time, OpenClaw had just come out, and I have been hearing quite a few horror stories online about how it would run rampant and delete things, or act in other destructive ways. I didn't quite want to risk that, so I decided to create an MCP server that would handle a few routine things that I do on my server, like checking the status of my zpool. This worked amazingly well: All I had to do was ask 'how is my server doing today?' and it would tell me the status of my Docker containers, my zpool, and some other stuff. I even added certain tools, to allow the LLM to update the system and restart it, among other things.

Eventually, though, I started wanting more than this approach could accomplish. It was very safe, but rigid since you have to create every tool yourself. By this time, a lot of the issues with OpenClaw were ironed out, and there was a new AI Agent on the block called [Hermes](https://hermesagent.com/), whose main advantage at the time was that it created its own skills from its interactions with you. They called this 'self-improvement' and it allowed it to get 'smarter' as you used it more.

Though it was still risky, I decided to install the Hermes agent (While also switching from a locally hosted language model to the Deepseek API, since I couldn't run a model with a large enough context window for Hermes) and allow it to control my server. I started small, doing the same things that I did with the previous MCP server I made. When it did those successfully, I tried a few more general tasks. Again, it did those very well and saved me so much time.

It's gotten to the point that I have confidence it can do 99% of the things I used to do by hand. Of course, I still watch the agent when it's performing its tasks, that will never change. But the time it's saved me it monumental! It's especially useful if something isn't working. For example, I had a piece of software that appeared not to be working and I wasn't sure why. However, I was also tired after a busy day and I really didn't want to spend the next hour debugging it. Not thinking it would work, I simply asked Hermes over discord "Why isn't this working?" and it managed to diagnose the issue to a new update that came out and a database in need of migration. It did this all without my input. It then performed the migration and pinned the version of the container, so something like this wouldn't happen again.

It's nothing short of a game changer, honestly. Of course, I think it's important that somebody who does this knows what they're doing and that they are supervising it while it runs. (Also, maybe think about adding a snapshot system for important data!)
