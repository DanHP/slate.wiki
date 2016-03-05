### Custom Domain Names
Though this is purely a subject for webserver provider, there are a few gotchas that you should be aware of if using GitHub pages.

#### CNAME (gh-pages)
GitHub pages handles custom domain names by the presence of a `CNAME` file in your projects `gh-pages` branch.  Since **slate** maintains this branch in the `deploy.sh` script, you have to add this file to the `sources` folder of your main repositories branch.  This will ensure that `deploy.sh` script copies to the `build` directory and publishes it to the `gh-pages` branch.

You `gh-pages` `CNAME` file contains the fqn of the custom domain that this page will present as.

#### CNAME (dns)
Once your `CNAME` entry is entered in your repository, you will need to add a `CNAME` record to your registrars DNS entry.  The `CNAME` entry in your DNS server points *from* the domain name you want to preset as, *to* the domain that the files actually exist on.  An example would be `api.company.com` -> `user.gitub.io`.  

Even though the directory isn't listed, GitHub will handle this on their end when they see the trafic originating from an `api.company.com` resolution.  That is why it is critical that you only have `api.company.com` in one GitHub CNAME file.