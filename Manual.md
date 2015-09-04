## Manual

### Introduction

The source for the Great Reading Adventure manual is located in the [`docs/`](https://github.com/MCLD/greatreadingadventure/tree/master/docs) directory of the repository.

The manual is formatted in [reStructuredText](http://docutils.sourceforge.net/rst.html) and [CommonMark](http://commonmark.org/) (a fork of [Markdown](http://daringfireball.net/projects/markdown/)). The Python tool [Sphinx](http://sphinx-doc.org/) can be used to build the documentation and (via GitHub integration) [Read The Docs](https://readthedocs.org/) automatically rebuilds the documentation upon commit and hosts it at [manual.greatreadingadventure.com](http://manual.greatreadingadventure.com/).

### Contributing

Anyone is welcome to contribute to the manual.

#### If you have commit access to the repository

The easiest method is to edit the documentation files directly in your Web browser. When you select a file in the `docs/` directory of the project you'll see a pencil icon in the top right corner of the frame. Selecting that pencil will allow you to edit the file directly (with a preview window for Markdown to review your changes). Once your changes are committed, Read The Docs will rebuild the [hosted manual](http://manual.greatreadingadventure.com/).

#### If you do not have commit access to the repository

You'll need to follow these steps:

1. [Fork the repository](https://help.github.com/articles/fork-a-repo/) by clicking the fork button in the top right corner of the screen. This will create a copy of the Great Reading Adventure repository in your personal list of repositories.

2. Edit the files in your copy of the repository. You can use the pencil icon to edit the files in your fork.

3. Once you are satisfied with your changes, [send a pull request](https://help.github.com/articles/creating-a-pull-request/) which tells us that you'd like your changes incorporated back into the main Great Reading Adventure repository.

#### Editing the files on your computer

The best approach to editing files locally is to install [GitHub Desktop](https://desktop.github.com/) and  [clone the repository](https://help.github.com/desktop/guides/contributing/cloning-a-repository-from-github-desktop/) (or a fork if you do not have commit privileges) to a local location on your computer.

In your local copy, you can edit the files using the editing tool of your choice. The main index (index.rst) is formatted in reStructuredText. For simplicity, other files in the repository can be formatted in CommonMark/Markdown.

Once your edits are complete, you can [commit your changes and sync them back to GitHub](https://help.github.com/desktop/guides/contributing/committing-and-reviewing-changes-to-your-project/). If you are working in a fork, you can then [send a pull request](https://help.github.com/desktop/guides/contributing/sending-a-pull-request/).