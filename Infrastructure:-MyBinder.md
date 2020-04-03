Using MyBinder: basics
=====================

Table of Contents
=================

   * [Basics of Using MyBinder as a User](#basics-of-using-mybinder-as-a-user)
      * [Safety net for the ephemeral nature of sessions](#safety-net-for-the-ephemeral-nature-of-sessions)
      * [Tips to keep your session active](#tips-to-keep-your-session-active)
      * [Other limitations you may run into](#other-limitations-you-may-run-into)
      * [Sharing links](#sharing-links)
   * [Featured Tour Stops](#featured-tour-stops)
   * [Basics of Using MyBinder as a Content Maker/For Training](#basics-of-using-mybinder-as-a-content-makerfor-training)
      * [The URL is the key](#the-url-is-the-key)
      * [Configuration files allow you to control the environment](#configuration-files-allow-you-to-control-the-environment)
      * [Configuring your repository](#configuring-your-repository)
      * [Getting data into your Binder](#getting-data-into-your-binder)
      * [These are full linux machines](#these-are-full-linux-machines)
      * [Switching interfaces](#switching-interfaces)
      * [Dashboards and more are possible](#dashboards-and-more-are-possible)
      * [Limitations](#limitations)
      * [Safety net for the ephemeral nature of sessions](#safety-net-for-the-ephemeral-nature-of-sessions-1)
      * [Tips to keep your session active](#tips-to-keep-your-session-active-1)
      * [Other helpful advanced extensions](#other-helpful-advanced-extensions)
      * [Quality of life suggestions](#quality-of-life-suggestions)
      * [To use for teaching basics](#to-use-for-teaching-basics)

Basics of Using MyBinder as a User
==================================


At its core, the URL for a link to trigger launching a session via MyBinder.org points at the MyBinder.org site and the source repository / content / archive. Optionally, it may point out a specific app/view to launch as well, such as RStudio or Voila. Often these are associated with 'badges' that allow highlighting the link to click to launch.

All the badges you'll see around are simply make it easier to find what you should click to launch the session. The URL is what does the magic.

Start up may take some time. Be patient. 

Even if you had a launch take place rather quickly, and go to launch again a short time later, you may find now it takes a long time. This may occur if any additional content had been added to the added that triggered the need for a new build or your were sent somewhere in the public federation of servers where this repo had not yet been built.

Once things start, the notebook structure is largely meant to be self-explanatory. You can run a cell using the run icon or `shift-enter`.

Keep in mind because these are running on remote machines and are temporary and isolated, you cannot really mess anything up. Even if you issue a command to delete all the files on the drive. You can just close that window and start another session.

Terminals are availabe and you can author text files. Changing the text files to end in various extensions can be used for scripting. For example, you can edit the name of a file to end in `.py` to make a Python file.

Uploads and downloads between your local machine and the remote site are available. Downloads of anything useful are encouraged.

**MyBinder.org instances are temporary!** The service will generally have a safety net for you when using Jupyter; however, it is best to save anything you are working on back to your local computer often. A suggested usage pattern is to compose your code locally in a text editor or interactive development environment (IDE) (Not Microsoft Word or Wordpad) and place that code into the remote session in the form of a script or notebook cell. Keep in mind with JupyterLab, you can drag and drop from your local machine to the session file navigation panel.

Safety net for the ephemeral nature of sessions
-----------------------------------------------
This is for Jupyter based sessions:

[How-to: Getting your notebook after your Binder has stopped](https://discourse.jupyter.org/t/getting-your-notebook-after-your-binder-has-stopped/3268?u=fomightez)


Tips to keep your session active
--------------------------------

Sessions will time out after ten minutes of activity. Remember in most sessions, you have [a safety net available](https://discourse.jupyter.org/t/getting-your-notebook-after-your-binder-has-stopped/3268?u=fomightez) if you produce something useful and want to continue.

Run any code within 10 minutes to keep active.

Running a terminal seems to keep things acitve.  
RStudio seems to keep things active.

6 hours is the upper limit a session can run because the node it runs on will be culled no matter what.


Other limitations you may run into
----------------------------------

Launched sessions have limited resources, see [here](https://mybinder.readthedocs.io/en/latest/faq.html#how-much-memory-am-i-given-when-using-binder).

Security. Don't put anything there you don't wish being seen.
Security/privacy: Privacy and security is taken seriously by the Binder team; however, "it is a free, public service that is open to the world, and you should never share sensitive or personal information within a Binder repository." See the [FAQ](https://mybinder.readthedocs.io/en/latest/faq.html#how-does-mybinder-org-ensure-user-privacy) for more information on these topics.

FTP is blocked.  You can use `curl`, `wget`, or `git clone` for transfers during a running session. 


Sharing links
-------------

Hopefully, you'll be provided links that work to launch Binder sessions. What happens though if you want to point someone else at the notebooks or app you are viewing? You don't want to simply copy the URL of the session since it is temporary and only meant for you. You only want to share links that begin like this: `https://mybinder.org/v2/ ... `. See [here](https://github.com/biovcnet/biovcnet.github.io/wiki/MyBinder#the-url-is-the-key) for more information.


----------


Featured Tour Stops
===================

- [the MyBinder.org landing page](https://mybinder.org/)

- [Configuration files](https://mybinder.readthedocs.io/en/latest/config_files.html)

- [Example Binder Repositories](https://mybinder.readthedocs.io/en/latest/sample_repos.html) / [Github Example listing](https://github.com/binder-examples)

- [Using R with Jupyter / RStudio on Binder](https://github.com/binder-examples/r)

    Jupyter+R: [![Binder](http://mybinder.org/badge_logo.svg)](http://mybinder.org/v2/gh/binder-examples/r/master?filepath=index.ipynb)

    RStudio: [![Binder](http://mybinder.org/badge_logo.svg)](http://mybinder.org/v2/gh/binder-examples/r/master?urlpath=rstudio)

- [JupyterLab Demo](https://github.com/jupyterlab/jupyterlab-demo). Same one is available at TryJupyter.org

    [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/jupyterlab/jupyterlab-demo/master?urlpath=lab)

- [JupyterLab Binder example repo](https://github.com/binder-examples/jupyterlab) that presently includes more recent version of JupyterLab than the demo

    [![Binder](http://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/binder-examples/jupyterlab/master?urlpath=lab/tree/index.ipynb)

- [Jupyter Desktop Server](https://github.com/fomightez/jupyter-desktop-server)

    [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/fomightez/jupyter-desktop-server/master?urlpath=desktop)

- [Volia Gallery](https://voila-gallery.org/)

- [Jupyter-RISE notebook-based slideshow](https://github.com/binder-examples/jupyter-rise)

     [![Binder](http://mybinder.org/badge.svg)](http://mybinder.org/v2/gh/binder-examples/jupyter-rise/master?filepath=index.ipynb)

     Jupyter-RISE+R: [![Binder](http://mybinder.org/badge_logo.svg)](http://mybinder.org/v2/gh/fomightez/Jupyter-RISE-R/master?filepath=index.ipynb)  <-- Jupyter-RISE with an R kernel | [Repo link](https://github.com/fomightez/Jupyter-RISE-R)

- [My Example Advanced Binder](https://github.com/fomightez/bendit-binder)

     [![badge](https://img.shields.io/badge/launch-bend.it-579ACA.svg?logo=data:image/png;base64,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)](https://mybinder.org/v2/gh/fomightez/bendit-binder/master?urlpath=lab/tree/index.ipynb)

Repo meant to be used for launches for learners doing intro stuff: 
https://github.com/fomightez/BVCN-Jupyter_base

Repo meant to be used possibly by instructor because can show active, runnable code cell as RISE slideshow:
https://github.com/fomightez/BVCN-Jupyter_rise



-----------



Basics of Using MyBinder as a Content Maker/For Training
=============================================================

The main point of the MyBinder.org service is to allow you to share links that will launch sessions where specified software, data, and scripts are available to a user to run. This is to make things more reproducible and lower the barriers between those sharing the resources and those using the resources by eliminating the need for complex installations.

[Binder/MyBinder Documentation](https://mybinder.readthedocs.io/en/latest/)

You can point the MyBinder service at any Github repo (and several other repository / content / archive hosts) and it will build an image based on that and serve it to you with the contents. The environment will just be a default Python environment though. You'll want to use configuration files, see [here](https://mybinder.readthedocs.io/en/latest/config_files.html).

Any change to the source site will trigger building a new image when someone points the MyBinder service at the source again. For GitHub repositories, a change is any commit.


The MyBinder service will direct traffic to the various computational resources within the public Binderhub federation. The individual members are highlighted at the top of [the MyBinder.org landing page](https://mybinder.org/).

Because these individual resources within the federation are not directly sharing, you'll notice a new round of building takes place again on any different resource to which you are directed. You can use the `show` toggle on the bar where it says `Build logs` if you want to monitor this process.



The URL is the key
------------------

At its core, the URL for a link to trigger launching a session via MyBinder.org points at the MyBinder.org site and the source repository / content / archive. Optionally, it may point out a specific app/view to launch as well, such as RStudio or Voila. Often these are associated with 'badges' that allow highlighting the link to click to launch.

Examples of links to share:

- https://mybinder.org/v2/gh/jupyterlab/jupyterlab-demo/master?urlpath=lab
- https://mybinder.org/v2/gh/fomightez/circos-binder/master?filepath=index.ipynb
- http://mybinder.org/v2/gh/binder-examples/r/master?urlpath=rstudio


If you see a link to something that looks like `https://hub.gke.mybinder.org/user/binder-examples-jupyterlab-f1bgcpuz/lab`, that is a link to an individual session, and is not something you'd share, as it is most likely expired. In other words, you cannot just copy the URL of your launched session, share it, and expect others to be able to use your content. (**This is a very common pitfall.** [Example](https://twitter.com/Fomightez/status/1235280511070883840).)

```diff
- EXAMPLES OF WHAT NOT TO SHARE:
```

- https://hub.gke.mybinder.org/user/binder-examples-jupyterlab-f1bgcpuz/lab
- https://hub.gke.mybinder.org/user/dgoldri25-rhodium-eey5jgxy/tree
- https://hub.gesis.mybinder.org/user/fomightez-circos-binder-puqb6hzo/notebooks/index.ipynb

Distinguishing features of what not to share:

- a string of alphanumerics towards the end.
- `hub` and a reference to a member of the public Binderhub federation at the start.


[The MyBinder.org landing page](https://mybinder.org/) can help with generating basic links. However, you'll need to customize for JupyterLab. It is best to find an example, such as [here](https://github.com/binder-examples/jupyterlab), examine the URL that is in the badge, and base the syntax pattern on it. See [here](https://github.com/binder-examples/jupyterlab#create-a-binder-link-that-points-to-jupyterlab) for more on this.

All the badges you'll see around are make it easier to find what you should click to launch the session. The URL is what does the magic.   
The Binder team provide a 'branded' badge to use. The links made by [The MyBinder.org landing page](https://mybinder.org/) offer the badges linked to the trigger URL in markdown or restructured text code that you can use in places that allow those forms of text.  Or you can customize a badge.

[Make custom badges](https://mybinder.readthedocs.io/en/latest/howto/badges.html)




Configuration files allow you to control the environment
--------------------------------------------------------

You can point the MyBinder service at any Github repo (and several other repository / content / archive hosts) and it will build an image based on that and serve it to you with the contents. The environment will just be a default Python environment though. You'll want to use configuration files:  
[Configuration files](https://mybinder.readthedocs.io/en/latest/config_files.html)

You can actually mix and match many kinds. For example, I often use `apt.txt` to install via `apt-get` alongside use of `requirements.txt` to handle items that can be installed via pip.

Some of the configuration otions are quite complex. `postBuild` and `start` configuration files are available for running tasks before the container is launched and after the session starts, respectively. The most complex option is the use of a `Dockerfile`. This will override any other configuration files, and so cannot be combined. It is also suggested you try to use the other more convenient files for configuration when possible.


You can though use `%pip install` and `%conda install` within a notebook to add things to the temporary environment post session launch.

The Binder team has made repositories with several examples of configurations. A lot of these are meant to also illustrate basics of common use, such as using with RStudio, with JupyterLab, etc.:

[Example Binder Repositories](https://mybinder.readthedocs.io/en/latest/sample_repos.html)

Because I note that the ones based on R, currently don't have direct links to the repositories, I point people [here](https://github.com/binder-examples) for the links to the R-based repostories and some more examples.

All these are set up to be used as 'template' repositories so that you can use that to make a copy for your own use as a basis.

For R users, there is the [Holepunch project](https://karthik.github.io/holepunch/) that has developed an R package makes it easier to make R-based repositories that launch via MyBinder.


Configuring your repository
---------------------------

For most needs, you can do all steps needed via the Github browser-based interface. There is no need for local use of git in those cases to edit your GitHub repository.

**Importantly, if you need to make an 'advanced' environment that requires `postBuild` and `start` configuration files, you'll need to move to using git local and push changes to your repostory**. The `postBuild` and `start` configuration files will look like you can edit them in the browser-based interface; however, editing that way destroys the permissions so that they cannot be executed as necessary. However, the error reports are vague when this is encountered, and so I am pointing it out here.

The tool that is building the environment behind-the-scenes looks for configuration files either in the root directory or in specially-named `binder` or `.binder` sub-directories. There is no way to make it look anywhere else at this time.

Any change to the source site will trigger building a new image when someone points the MyBinder service at the source again. For GitHub repositories, a change is any commit.

Getting data into your Binder
----------------------------------

[How to get data into your Binder](https://github.com/binder-examples/getting-data)

No use of FTP for transfer due to concerns about the potential for abuse. You can use `curl`, `wget`, or `git clone` for transfers during a running session. 



These are full linux machines
-----------------------------

The sessions launched via MyBinder.org are actually remote instances linux-based Docker containers. I would suggest using JupyterLab when possible as it makes availability of the terminal more obvious adn more conveniently used, see [here](https://github.com/biovcnet/biovcnet.github.io/wiki/Jupyter#jupyterlab) for more on the features of JupyterLab. RStudio connects to the terminal on its own.

Switching interfaces
--------------------

You can actually switch around between any available front-ends after a session launches. For example, all launches include Jupyter notebook in both the JupyterLab and classic interface. You can switch between these by using the URL. For more on that, see [here](https://github.com/binder-examples/jupyterlab#start-jupyterlab-after-you-start-your-binder).

For the basic, common switch of JupyterLab to the classic notebook interface, there is actually a menu option: `Help` > `Launch Classic Notebook`.

Dashboards and more are possible
--------------------------------

Because these are full remote instances, in addition to the tpyical Jupyter interfaces and RStudio, more complex offerings are possible such as dashboards (examples: [Voila](https://voila-gallery.org/) and [appmode](https://github.com/oschuett/appmode)) and even full graphical linux desktops, see [here](https://discourse.jupyter.org/t/webbrowser-module/2701/5?u=fomightez) for a description of a demo that can be run [here](https://github.com/fomightez/jupyter-desktop-server).





Limitations
-----------

- **MyBinder.org instances are temporary!** The service will generally have a safety net for users of Jupyter. See below. 6 hours is the upper limit a session can run because the node it runs on will be culled no matter what.

- Launched sessions have limited resources, see [here](https://mybinder.readthedocs.io/en/latest/faq.html#how-much-memory-am-i-given-when-using-binder).


- Environments are repository based. In other words, for all items meant to be run in a single session, the configuration files should specify all requirrments. You can also specify some installs via use `%pip install` and `%conda install` within a notebook. While possible, this is not suggested for reproducibility as this may lead to certain parts not working if they are run out of order.

- No use of `sudo` in a launched session. You are meant to handle complex installs in the building stage. You can, though, use `%pip install` and `%conda install` within a notebook to add things to the temporary environment.

- No use of FTP for transfer due to concerns about the potential for abuse. You can use `curl`, `wget`, or `git clone` for transfers while sessions are running. Other options for linking to data are discussed [here](https://github.com/binder-examples/getting-data).

- **By default**, the number of concurrent sessions per repo is limited to 100 per repo. I have talked to the Binder team and they'd by happy to bump that limit up for certain repositories if we coordinate with them ahead of time. (I'd [Wayne] would be happy to help with this.) I'll mention this in case time isn't left for coordination: One work-around is to have multiple versions of the same repository. In a pinch, there are ways to **temporarily** route the launches to specific zones in the federation. Please feel free to discuss this with me (Wayne Decatur) if you feel or find you need this.

- Security/privacy: Privacy and security is taken seriously by the Binder team; however, "it is a free, public service that is open to the world, and you should never share sensitive or personal information within a Binder repository." See the [FAQ](https://mybinder.readthedocs.io/en/latest/faq.html#how-does-mybinder-org-ensure-user-privacy) for more information on these topics.

- There is presently no real-time collaboration. It is in the works for Jupyter, in general. Offering richer features like this is part of what JupyterLab is about and why I am suggesting this be used as the Jupyter notebook interface when possible.


Safety net for the ephemeral nature of sessions
-----------------------------------------------

This is for Jupyter-based sessions:

[How-to: Getting your notebook after your Binder has stopped](https://discourse.jupyter.org/t/getting-your-notebook-after-your-binder-has-stopped/3268?u=fomightez)

Tips to keep your session active
--------------------------------

Sessions will time out after ten minutes of activity. Remember in most sessions, you have [a safety net available](https://discourse.jupyter.org/t/getting-your-notebook-after-your-binder-has-stopped/3268?u=fomightez) if you produce something useful and want to continue.

Run any code within 10 minutes to keep active.

Running a terminal seems to keep things acitve.  
Running RStudio seems to keep things active.

6 hours is the upper limit a session can run because the node it runs on will be culled no matter what.


Other helpful advanced extensions
---------------------------------

The mechanism under 'How-to: Getting your notebook after your Binder has stopped' relies on an extension that runs in JupyterLab.

There are lots of others. Probably handy in the context of the BVCN:

- [Jupyter-RISE notebook-based slideshow](https://github.com/binder-examples/jupyter-rise) - auto-launching version served via MyBinder so users can have active version later. Useful for displaying code and more in talks. ([Jupyter-RISE with an R kernel](https://github.com/fomightez/Jupyter-RISE-R))
- [Visual Debugger for Jupyter](https://github.com/jupyterlab/debugger)
- [table of contents extension, jupyterlab/toc ](https://github.com/jupyterlab/jupyterlab-toc)
- [file directory archiving tool, jupyter-archive](https://github.com/hadim/jupyter-archive)
 
For those looking for demonstrations of those last two, they are available in sessions launched from [here](https://github.com/fomightez/bendit-binder).


Quality of life suggestions
--------------------------- 

For complex builds, it is suggested you trigger a build for your repository by clicking on the appropriate MyBinder link. This is meant to be done after you have updated your work and want to share the results. Preferably, do this in the zone in which most users may use it. This will help lessen the initial launch times that users encounter. 

There are ways to separate content from the repository that builds the environment. This allows more convenient altering of the related content separately without triggering a rebuild of the underlying image with each update, see [here](https://discourse.jupyter.org/t/tip-embed-custom-github-content-in-a-binder-link-with-nbgitpuller/922) for discussion. I'd (Wayne) be happy to discuss options further with individuals as there are some choices to be made and one of them would be classified as advanced.

Point folks at [nbviewer](https://nbviewer.jupyter.org/) for rendering static notebooks. The GitHub rendering has improved although it is not as reliable and doesn't render some aspects such as active javascript while nbviewer does.

To use for teaching basics
--------------------------

Repo meant to be used for launches for learners doing intro stuff: 
https://github.com/fomightez/BVCN-Jupyter_base

Repo meant to be used possibly by instructor because can show active, runnable code cell as RISE slideshow:
https://github.com/fomightez/BVCN-Jupyter_rise


----------------


