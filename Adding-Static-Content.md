dep### Adding Static Content
There will be times when you will want to add files to your website outside the control of the **slate** build system.  Files or folders that **slate** does not explicitly control are simply copied over to your sites root directory.

#### Folder Structure
Slate has two primary folders that it works with:

1. **source**: As the name implies, this is the folder where source files are kept.
2. **build**: This is the folder where files that are processed by slate are deposited.  Files or folders that exist in **source** that slate does not process, or know what to do with, are copied over to **build** when the `deploy.sh` script is run.

So in summary, anything in **source** will either be processed or copied to **build**.  The result is then pushed to the proper branch (defaults to `gh-pages`).  
