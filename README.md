# trust-store-comparison

Nothing to compile, just some bash, perl, and python3 scripts. A typical
`make` will try fetch-certs (twice, to allow for EAA issues) to get
the latest certs and then create output.

*Right now this work on Akamai, and will need some tuning to make it
work elsewhere.  PR's accepted.*

If you run this script on, say, a Linux host, but want to view the
generated files somewhere else, make sure to copy `*.html` and `*.js`
to the other machine.

Also, in Perforce //docs/esp/eng/stability/tools/cacheck has a script
to check for global_server.xml expirations, etc. That script (which I
wrote) is the basis for the split-* scripts.

Here's a list of the scripts.

## fetch-certs

Fetches certs from Apple, Google/Android OpenSource, Google Chromium trust
store, Microsoft, Mozilla, and Akamai perissive-set and global-server
contents.  It actually uses a public GitHub repo to get the external certs.
Each trust store has its own directory.  Environment variable LSG can
be set to point to which LSG host to use.

## make-page

Generates an HTML page, called `index.html`, that contains the comparisons.
That page includes `jquery.min.js` and `jquery.tablesorter.min.js` to do the
table/column cleverness.  Put all three files in the same directory and point
your browser there.

Also generates a public markdown file of our permissive set, and tries to
update the file in the https://github.com/akamai/akamai-certificate-store
repository.

## check-ski

A script to check all the certs, in each directory, and see if there
are any that share the same Subject Key Identifier

## find-lone-certs

Lists any certs in `global_server.xml` that are not in any set.
