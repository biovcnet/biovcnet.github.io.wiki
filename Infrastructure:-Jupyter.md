Jupyter: basics
================

Jupyter ecosystem overview
==========================

![jupyter ecosystem overview](https://miro.medium.com/max/4005/1*lz2yH1jyAlILFF9hZNtFPg.jpeg)

*This image was created by [Scriberia](http://www.scriberia.co.uk/) for [The Turing Way](https://zenodo.org/record/3695300#.XnvLVNNKhp8) community and is used under a CC-BY licence. [Zenodo record](https://zenodo.org/record/3695300#.XnvLVNNKhp8).*

[Overview: The superheroes and the magic wand by Georgiana Dolocan](https://blog.jupyter.org/the-superheros-and-the-magic-wand-596acaab722a)




JupyterHub
==========

Allows sharing resources, environments, and notebooks. The BinderHub that underlies MyBinder.org is a JupyterHub at its core.


JupyterLab
==========

An integrated development environment (IDE) that is the 'next step' in Jupyter evolution. You can run and edit Jupyter notebooks in it. (**As it is more functional and the direction the project is heading, it has been suggested we focus on use of this interface for BVCN use when possible.**)

While this software can certainly be installed and used locally, much of what we will use for sharing resources in the BVCN will rely on use of remote JupyterHub-based sharing of notebooks. In particular, JupyterLab can be conveniently used in your browser for active coding via sessions served remotely by MyBinder.org. As there are some differences between working there and locally on your own machine, we have provided [a quick introduction to using Jupyter notebooks via MyBinder.org](https://github.com/biovcnet/biovcnet.github.io/wiki/Infrastructure:-MyBinder#basics-of-using-mybinder-as-a-user).

Features:

- You can also simultaneously use the terminal attached to a specific notebook.
- You can use the terminal as if the notebook interface wasn't available. Can use the Python or IPython consoles there.
- Drag and drop from your local computer to the file navigation pane to upload.
- You can arrange the windows (panes) however you want. 
- Easily edit a notebook by using multiple views of it to easily drag and drop cells between parts of the notebook.
- Custom viewers rendering interactive visualizations many types of data.
- Extensions to add functionality. Example is the one you can use to save your notebook or continue working soon if your session dies, see [here](https://github.com/biovcnet/biovcnet.github.io/wiki/MyBinder#safety-net-for-the-ephemeral-nature-of-sessions). See more examples [here](https://github.com/biovcnet/biovcnet.github.io/wiki/MyBinder#other-helpful-advanced-extensions). JupyterLab enables fancier extensions than the classic notebook.
- Features line and cell magic commands that expand on IPython abilities.
- supports markdown and code as cells.
- Cell folding and parts of cell folding that is respected upon subsequent viewings.
- Includes the classic notebook as an interface you can use, see [here](https://github.com/biovcnet/biovcnet.github.io/wiki/MyBinder#swtiching-interfaces).

[JupyterLab Documentation](https://jupyterlab.readthedocs.io/en/stable/)

[Video demo of JupyterLab](https://youtu.be/A5YyoCKxEOU)

[JupyterLab hands-on demo](https://mybinder.org/v2/gh/jupyterlab/jupyterlab-demo/try.jupyter.org?urlpath=lab)

Classic Jupyter notebook
========================

This evolved from the IPython notebook project. Beyond ability to use Python in the notebook, it adds ability to use Julia, R, and many other open source languages as computational kernels associated with a notebook. Includes a terminal. 

While this software can certainly be installed and used locally, much of what we will use for sharing resources in the BVCN will rely on use of remote JupyterHub-based sharing of notebooks. In particular, classic Jupyter notebooks can be conveniently used in your browser for active coding via sessions served remotely by MyBinder.org. As there are some differences between working there and locally on your own machine, we have provided [a quick introduction to using Jupyter notebooks via MyBinder.org](https://github.com/biovcnet/biovcnet.github.io/wiki/Infrastructure:-MyBinder#basics-of-using-mybinder-as-a-user).

Features:

- supports markdown and code as cells.
- Features line and cell magic commands that expand on IPython abilities.
- Uploads and downloads from the dashboard.
- You can use the terminal as if the notebook interface wasn't available. Can use the Python or IPython consoles there.
- Extensions to add functionality.


An introduction to the notebook concept and the the classic notebook interface is [here](https://mybinder.org/v2/gh/ipython/ipython-in-depth/master?filepath=binder/Index.ipynb).


