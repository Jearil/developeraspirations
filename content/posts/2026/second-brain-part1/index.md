+++
date = '2026-06-23T10:14:26-07:00'
draft = true
title = 'Second Brain Part 1'
+++

At work I've been required to do a lot more with AI. I work at Google, so AI is pretty big there right now. And while I do find that I have to write less code as I more explain structures, the work of crafting a program is still there. However, since it does speed up development for me at this point, I decided that I should utilize the tool for my personal projects as well. This is partly to get better at using AI, but also to just write things that I otherwise wouldn't have time to write. In addition, incorporating local AI in some of these tools can allow me to do some things I just couldn't before.

# The Problem

One project that has become more important to me lately is to create a second brain. I find that I often need to take a quick note about something that I don't want to forget. However, I run into problems when I'm taking that note. First, what app do I use? There's thousands of options and while I was researching them, I couldn't find one that did what I actually wanted which was to handle the filing portion for me. When I have a thought or an idea I want to remember, I usually just want to jot it down quickly. That idea or note becomes useless if I can't later find or act upon it. A jumble of Google Keep or Obsidian notes that are loosely thrown together isn't helpful. Going through those notes later to organize them takes a lot of time which I'm frankly not going to spend. It would be nice to have a system that would help me both organize and surface my notes and ideas.

# Requirements

With the above problem to solve, the rquirements start to form. On a basic level my second brain needs to do the following:

1. **Capture First** - The main page of the app needs to be a place where I can either write or talk to it in order to get ideas out as quickly as possible.
2. **Self Organization** - The system should be able to automatically file away all notes into their appropriate locations automatically.
3. **Surface Important Items** - Things that I need to deal with should be surfaced so that I remember them.
4. **Easy to Query** - Finding information should be easily done with a simple text or voice command.
5. **Open Formats** - All of my data should be in easily readable open formats. Nothing propriatary or binary. I even want to stay away from storing my useful data in a database as that's not easy for a human to just query.
6. **Cheap** - Either self-hosted or able to be served by some sort of free hosting solution.

These basic requirements would hopefully give me an app that I can use wherever I am to quickly and cheaply file my thoughts and re-surface them when needed. Five years ago I would have said that number 2 and 4 would have been incredibly challenging to the project to code, but they are the two most important pieces. Luckily, we live in a world where those challenges are now possible with off the shelf open source software.

![The concept of my seocnd brain - created with Gemini](second-brain.png)

# Teravangian

I'm a huge fan of [Brandon Sanderson](https://www.brandonsanderson.com/), especially his [Stormlight Archives](https://www.brandonsanderson.com/pages/the-stormlight-archive-series) series. One of my favorite characters is Teravangian, who gained a boon from a being that gifted him with a perfect day of superhuman supreme intelligence. On that day he was so smart that he could predict the future because he could play out the possibilities in his mind and know the most likely outcomes. He wrote everything he could down all over a room and those details together became known as "The Diagram". The Diagram was the vault of all of the knowledge he wrote down for that one day.

I named the project `Teravangian` after that character and the vaults where my data is stored is known as The Diagram.

# The Tech

## Go and Cloudflare

The Teravangian project is written in Go because I wanted a small fast binary that's statically typed and without a large runtime (which excluded python and the JVM). I thought about Rust, but I felt that Go was a bit more mature for this use case. The project has a web-based UI for capturing, querying, displaying, and editing data. It's the primary way of interfacing with The Diagram, but not the exclusive one.

Go makes small and fast binaries with very little overhead so it makes local hosting for testing easy. However, most of the time I'm going to want to be able to access Teravangian while away from my house, and that's where [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) comes into play.

Cloudflare Tunnels is an easy to set up and free (if it's for a smal personal project like this one), tunnel system that lets you host a service on your local network and associate it with a domain name while not exposing your machine or internal network to the dangers of the internet. You don't need to open any ports on your router, nor do you have to harden your machine or app from exposure. Cloudflare itself provides a security gateway that prevents anyone but authorized users from accessing your local service. I connected mine up to a subdomain of developeraspirations.com. I can go to that site, authenticate with Cloudflare, and my local machine is now handling my requests. I would highly recommend it, and it's what really helps solve requirement `6` because I don't need to use any cloud hosting.

## Obsidian and Markdown

Before creating Teravangian, my main note taking application was [Obsidian](https://obsidian.md/). Obsidian uses simple portable markdown files and interconnected wiki links between entries. Even though it's a closed source program, the data format for it is completely open and easily read in other apps or reused. I decided to base my data format on Obsidian, with all of my notes and projects in markdown files and in a folder structure compatible with Obsidian. The Diagram in Teravangian is also a valid Obsidian vault. I can open and edit data in Obsidian, save it, and it will appear in Teravangian just fine.

This handles number `5` on my requirements list as even if I decide to stop using the project, I would still have all of my data in plain markdown files that I can use with Obsidian or any other markdown editor.

# Main Paths

Teravangian is broken up into 4 main paths. `Capture`, `Browse`, `Ask`, and `Dashboard`.
