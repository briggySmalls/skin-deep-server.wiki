## Introduction

Articles are for online content (compared with Events or [Products](./Products)).

Editing of articles is accessed from the admin via the **Articles** menu item in the side bar.

## Creating an article

The following section details how to create a new article.

### Opening the editor

You can initiate creating an article a number of ways:

- Hover over the **➕New** button in the header bar and select **Article**
- Hover over the **Articles** button in the side bar and select **Add Article**
- Or
  - Navigate to all articles by clicking the **Articles** menu item in the side bar
  - Click **Add Article** next to the _Articles_ title

### Content

The main content of _any_ post (not just Articles) is captured using Wordpress' new [Gutenberg](https://wordpress.org/gutenberg/) editor. All content is broken down into 'blocks' that may be combined and reordered.

Content will probably be supplied almost entirely using the _Paragraph_ blocks, perhaps with a few _Heading_ and _Image_ blocks mixed in.

### Attributes

There are some important Article attributes that are used to provide functionality on the front-end (e.g. navigation). Some attributes must be supplied for _all_ Articles. To provide these:

1. Ensure that the **Document** tag in the sidebar is selected to view the post attributes.
1. Provide at least one category _aside from the default 'Online Articles'_ by checking the relevant tick box(es). This will be displayed in various places to encourage readers to find related content.
1. Provide a featured image by clicking **Set featured image**. This will be used as the post thumbnail all over the site, and blown up big on the article's page itself.
1. Provide one or more authors by typing their name. If they have already been added to the system their name should appear once you've started typing. This will be shown on an Article page and will link to all Articles that that person has authored.
1. Provide an excerpt by typing into the free text box. This is used as a sneak peek of the Article's content when showing a collection of Articles.

Note: Don't worry about the **Permalink** attribute (URL of the Article's web page). Wordpress does a good job of guessing what the link should be based on the title. However if it gets it wrong you can always change it manually.

Note: Tags are not displayed anywhere on the site at present.

#### Video

Some Articles' main content is a video, and need to styled specially. The website can be instructed to do this by configuring the following attributes:

1. Ensure that the **Document** tab in the sidebar is selected to view the post attributes.
1. Change the **Post Format** to _Video_. This will reveal further attributes to set.
1. Scroll down to the **Featured Video** embed attribute, and provide a URL for the video source.

Note: you will not be able to submit edits to an Article if you have set it to video format _without supplying a featured video URL_. Instead the attribute will be annotated with an error message.

The video will now:

- Be grouped with other video Articles in a special video collection
- Replace where the image usually appears on an Article's page with the video
- Style the Article page appropriately for viewing videos

#### Magazine

Some Articles will be content that was published in a print magazine. These Articles should be linked to the Product in the shop so that we can encourage readers to buy it if they like what they see. To do so:

1. Ensure that the **Document** tab in the sidebar is selected to view the post attributes.
1. Scroll down and select the magazine from the select box marked **Magazine**