### Slate installation (Windows)
To setup slate in a Windows environment, you will need a few prerequisites.

1. [NodeJS](https://nodejs.org/en/download/) - NodeJS is used for some debugging
and rendering capabilities of slate.  It is not strictly required, but some
operations will produce errors if you don't have it.  Best to go with the 64-bit
MSI option.
2. [Cygwin](https://cygwin.com/install.html) - Cygwin will provide `git`,
`ruby` and `bash` as well as a selection of compiler suites that may be
required for other dependencies.  Although most of these can be met with native
windows builds, the cygwin editions are better suited.  You will want to toggle
the **Base**, **Devel** and **Ruby** categories from **Default** to **Install**.
This will consume about *8GB* but is far and away the simplest way.
3. [Atom Editor](https://atom.io/) - The Atom is a good free editor with tons of
   features for markdown and html.  MarkdownPad Pro is another good commercial
   alternative.

#### Steps
1. [NodeJS](https://nodejs.org/en/download/)
    * Download [64-bit MSI](https://nodejs.org/en/download/) (unless your on
    32-bit system)
    * Install into default location.
    * Check "Add to Path" during installation.
2. [Cygwin](https://cygwin.com/install.html)
    * Download [64-bit setup](https://cygwin.com/install.html) program (unless
    your on 32-bit system).
    * Run setup picking defaults until package selection.
    * Click the word **Default** next the category **Base** until it toggles to
    the word **Install**.
    * Do the same for category **Ruby** and **Devl**.
    * Click **Next** to install.  It will take time and *8GB* of storage.
    * Post Install steps.
        * Launch Cygwin batch file.
        * Launch make your profile bin dir for ruby gems.
            * `mkdir ~/bin` 
        * Add the ruby gems to your path.
            * `export PATH=$PATH:~/bin`
3. [Atom Editor](https://atom.io/)
    * Download [Windows Installer](https://atom.io/download/windows) and accept
    defaults.
    * Setup Proxy if needed (it may fix some package install failures):
        * Open Control Panels
        * Type `environment` in the control panel search box.
        * Edit environment variables for your account.
        * Click **New**
        * Variable Name = **http_proxy**
        * Fill in your company proxy in the value field.
        
### What Now?

The next step is to [learn how to edit `source/index.md` to change the content of your docs](Markdown-Syntax).