# MTE Web Interface 

Once installed, the MTE web interface accesses the Solr DB with extracted relations.

MTE web interface consists of the following components:  
1. Solr database. 
2. Flask python code. Flask python is used to query Solr database, and then return results in JSON format to front-end Javascript code.  
3. HTML, Javascript, CSS code.

## How to update it with changes?
### Obtain a copy of the latest code
### Versioning  
Code should be versioned following [Semantic Versioning 2.0.0 standards](http://semver.org/). Given a version number MAJOR.MINOR.PATCH, increment the:  
1. MAJOR version when you make incompatible API changes.  
2. MINOR version when you add functionality in a backwards-compatible manner.  
3. PATCH version when you make backwards-compatible bug fixes.
### Deploy to your machine:
The following is an example of local setup on a machine named buffalo; adjust as needed for your environment.
1. Set up an Apache httpd web server on buffalo.
2. Create `/proj/mte/www/html/` to store the html/css/javascript code and `/proj/mte/www/cgi/` to store python code. We created dev (`/proj/mte/www/html/dev/`, `/proj/mte/www/cgi/server/solr_adapter_dev/`) and ops (`/proj/mte/www/html/`, `/proj/mte/www/cgi/server/postgres_adapter/`) versions of the code in these two directories, and tested the changes in dev before merging them to ops code. 

### Deploy to an Apache httpd web server:
1. [Install Apache httpd web server](http://httpd.apache.org/docs/2.4/install.html). 
2. Clone MTE github repository.

`git clone git@github.com:wkiri/MTE.git`

3. Copy /PATH/TO/GIT_REPO/web_interface directory to httpd html container. The html container is defined by "DocumentRoot" in httpd.conf file. 

4. Modify /PATH/TO/HTTPD_HTML_CONTAINER/web_interface/server/solr_adapter_app.wsgi. 

Change 

`sys.path.insert(0,"/proj/mte/www/cgi/server/solr_adapter")` 

to

`sys.path.insert(0,"/PATH/TO/HTTPD_HTML_CONTAINER/web_interface/server/solr_adapter")`

5. [Configure VirtualHost via mod_wsgi](http://modwsgi.readthedocs.io/en/develop/user-guides/quick-configuration-guide.html) to enable the functionalities in solr adapter. Please see an example of VirtualHost configuration below. Usually the `wsgi` module will be automatically installed when the Apache httpd server is installed, but sometimes the `wsgi` module may not be enabled by default. Check `httpd.conf` to make sure that you have the `wsgi` module installed and enabled.

```
<VirtualHost *:80>
    ServerAdmin webmaster@flaskhelloworldsite.com
    ServerName www.flaskhelloworldsite.com
    ServerAlias flaskhelloworldsite.com
    ErrorLog /Users/youlu/Sites/FLASKAPPS/helloworldapp/error.log
    CustomLog /Users/youlu/Sites/FLASKAPPS/helloworldapp/access.log combined

    WSGIDaemonProcess helloworldapp user=www-data group=www-data threads=5
    WSGIProcessGroup helloworldapp
    WSGIScriptAlias / /Users/youlu/Sites/FLASKAPPS/helloworldapp/helloworldapp.wsgi
    Alias /static/ /Users/youlu/Sites/FLASKAPPS/static
    <Directory /Users/youlu/Sites/FLASKAPPS/static>
        WSGIApplicationGroup %{GLOBAL}
        WSGIScriptReloading On
        Order deny,allow
        Allow from all
    </Directory>

</VirtualHost>
```




