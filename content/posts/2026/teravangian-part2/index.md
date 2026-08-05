+++
date = '2026-07-02T11:47:28-07:00'
draft = true
title = 'Second Brain Part 2'
+++

In [part 1]({{< ref "/posts/2026/second-brain-part1" >}}) I went over why I wanted a second brain, the tech I built Teravangian on, and the `Capture` screen along with the categorizer that files everything for me. That leaves the other three screens: `Browse`, `Ask`, and `Dashboard`.

#### Upcoming projects and recent logs

Under the capture box is a list of upcoming projects with due dates sorted by their due date. This can be helpful as part of the primary first screen to know if there's anything you should be thinking about which helps with requirement `3`.

![I'm working on redesigning my pantry and maybe getting a new Washer and Dryer, so we can see the projects here along with the last several items that were captured.](logs.png)

Along with important projects, the most recent set of captures is also displayed. Each entry includes a link to the place where that data was filed so you can easily access it.

## Browse

Easily the second most important screen of the app is the `Browse` screen. This is the one that lets you view all of your data. It both helps with requirement `3` and just generally makes the app more useful to be able to browse and edit the data in it in a more traditional way.

![There's actually 3 versions of this page. This is the small desktop view. A larger desktop view uses multiple columns. And the mobile view has the tabs for each page along the bottom.](browse.png)

Items that need attention appear near the top. This includes things like a recent grocery list or a project with a nearby due date. After that, a selection of projects is displayed with the ability to drill into more projects if needed. In the future, projects will be sorted by most recently edited in this list as that usually indicates something is more pressing.

Below projects are any remaining lists that weren't surfaced at the top.

And finally we have notes. Both daily notes and standalone notes exist here. The daily notes are named after the day they were for. Daily notes eventually get rolled up into a monthly note 1 week after the month for it ends. So on the 8th of July, all daily notes from June get compiled into a single June note to keep this area less cluttered.

Standard notes are just that, notes that contain markdown data. They can be opened and appended to like most things. Editing can be done either via voice or through text. There's some basic markdown editing features to make it a bit easier to add new text into a note.

## Ask

I suspect as I use Teravangian more, finding where a note went will start to get more challenging. I called this out as something important in requirement `4`. The whole system has to be easy to query. This is where the another main use of an LLM on the server comes into play.

The `Ask` page allows a user to query their vault to find information hidden within it. Note only that, the user can also request that changes be made on their behalf to avoid doing them manually. It's currently running gemma4:26b under the hood with no access to the internet. However, there is also the option to use an online model such as Haiku or Sonnet in order to ask questions that might need external context. This option does expose the vault to an online model as an option.

![You can query your projects for specific things](ask.png)

While static querying is useful, I also think that some editing features are challenging to do manually. If I want to move something from one place to another, rather than copying and pasting text and then going back and deleting it, I can just ask Teravangian to do some of those edits for me.

![Something I tried to file as a task was accidentally added as a log. I could use Ask to move it for me](ask-change.png)

It gives a full diff view of the change it's going to make that you have to confirm. This way if it's hallucinating or misinterpreting you, you can avoid an incorrect change.

## Dashboard

The `Dashboard` view is the one I've spent the least amount of time on and use the least. It displays some statistics about your vault and acts as a secondary higher-level version of the `Browse` page. It's the page I'm the least sure about and it might get cut in future iterations. However it does do the best at handling requirement `3` right now.

![Both surfacing things that are due and things that haven't been changed recently so they might want to be looked at, the Dashboard is meant to be a place to get a higher level overview of your vault](dashboard.png)
