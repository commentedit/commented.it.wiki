This is a quick tutorial to explain how to have commented.it running on the RedHat OpenShift cloud.
Briefly, the advantages of this solution are:
* It's free for a basic usage.
* It's scalable (but not free anymore) if your website receive more traffic.
* You don't need to have your own SSL certificate to run under HTTPS.
* You can follow these instructions and do it yourself.

## Prerequisites

Create an [OpenShift free account](https://www.openshift.com/app/account/new).
Install the [OpenShift Client Tools](https://developers.openshift.com/en/getting-started-client-tools.html) and [Node.js](http://nodejs.org/).
At this point you should also have ```git``` installed (if you managed to install ```rhc```, that's the case).

Install some additional tools to "compile" Javascript. In a console, type:
```
npm install -g bower uglifyjs
```

## Create a cloud application for commented.it

Go to an appropriate directory and create the app from source:
```
rhc app create commentedit python-3.3 --from-code https://github.com/unkilodeplumes/commented.it &&
cd commentedit
```

At that point, note your app URL and your app UUID. You should see a line reading:
```
SSH to:  YOUR_APP_UUID@YOUR_APP_URL
```

Open the ```.gitignore``` file with any text editor and remove the lines:
```
/isso/js/embed.min.js
/isso/js/embed.dev.js
/isso/js/count.min.js
/isso/js/count.dev.js
```

Open the ```isso.conf``` file in the ```share``` sub-directory and change the line:
```
dbpath = /tmp/comments.db
```
for:
```
dbpath = /var/lib/openshift/YOUR_APP_UUID/app-root/data/comments.db
```
and complete the line:
```
host =
```
with your website domain name.

Create a new file called ```wsgi.py``` with the following content:
```python
#!/usr/bin/python
import os
import site

site.addsitedir(os.environ['OPENSHIFT_PYTHON_DIR'] + '/virtenv/')

from isso import make_app, config

application = make_app(config.load(os.environ['OPENSHIFT_REPO_DIR'] + '/share/isso.conf'))
```

Compile the Javascript:
```
make init &&
make js
```

Send everything to the server:
```
git add . &&
git commit -m "OpenShift install" &&
git push
```

## Add commented.it on your website

Make sure the main content (which others can suggest modifications to) is wrapped inside ```<article></article>``` HTML tags.
After the main content, add the following:
```html
<script data-isso="https://commentedit-YOUR_DOMAIN.rhcloud.com/"
        src="https://commentedit-YOUR_DOMAIN.rhcloud.com/js/embed.min.js"></script>
<section id="isso-thread"></section>
```

## Update commented.it

```
git pull --no-edit upstream master
make js
git commit -a -m "merge update"
git push
```