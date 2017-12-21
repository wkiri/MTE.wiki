# MTE Web Interface 

The most up-to-date MTE web interface is accessible via https://mte.jpl.nasa.gov/.  This accesses the Solr DB containing manually annotated relations from ~100 LPSC abstracts.  The full set of automatically extracted relationships (currently covers ~6000 LPSC abstracts from 2014—2016) is available at https://mte.jpl.nasa.gov/corenlp/.

MTE web interface consists of the following components:  
1. Solr database. The database is on buffalo machine.  
2. Flask python code. Flask python is used to query Solr database, and then return results in JSON format to front-end Javascript code.  
3. HTML, Javascript, CSS code.

## How to update it with changes?
### Obtain a copy of the latest code
The latest code is in web branch of this git repository. 
### Versioning  
Code should be versioned following [Semantic Versioning 2.0.0 standards](http://semver.org/). Given a version number MAJOR.MINOR.PATCH, increment the:  
1. MAJOR version when you make incompatible API changes.  
2. MINOR version when you add functionality in a backwards-compatible manner.  
3. PATCH version when you make backwards-compatible bug fixes.
### Deploy to buffalo machine:
System admin has setup an Apache httpd web server on buffalo, and created /proj/mte/www/html/ directory to put html/css/javascript code and /proj/mte/www/cgi/ directory to put python code. We have dev and ops versions of code in these two directories, so please test the changes in dev before merging them to ops code. The ops version of html/css/javascript code should be checked into /proj/mte/www/html/ directory, and dev version of html/css/javascript should be checked into /proj/mte/www/html/dev/ directory. For python code, the ops version should be checked into /proj/mte/www/cgi/server/postgres_adapter/ or /proj/mte/www/cgi/server/solr_adapter/ directory depending on data source, and dev version should be checked into /proj/mte/www/cgi/server/solr_adapter_dev/ directory (We don't have postgres adapter for dev code).

### Deploy to an Apache httpd web server:
1. [Install Apache httpd web server](http://httpd.apache.org/docs/2.4/install.html). 
2. Clone MTE github repository.

`git clone git@github-fn.jpl.nasa.gov:wkiri/mte.git`

3. Copy /PATH/TO/GIT_REPO/web_interface directory to httpd html container. The html container is defined by "DocumentRoot" in httpd.conf file. 

4. Modify /PATH/TO/HTTPD_HTML_CONTAINER/web_interface/server/solr_adapter_app.wsgi. 

Change 

`sys.path.insert(0,"/proj/mte/www/cgi/server/solr_adapter")` 

to

`sys.path.insert(0,"/PATH/TO/HTTPD_HTML_CONTAINER/web_interface/server/solr_adapter")`

5. [Configure VirtualHost via mod_wsgi](http://modwsgi.readthedocs.io/en/develop/user-guides/quick-configuration-guide.html) to enable the functionalities in solr adapter. Please see an example of VirturalHost configuration below. Usually wsgi module should be automatically installed when Apache httpd server is installed, but sometimes wsgi module may not be enabled by default. Check httpd.conf to make sure that you have wsgi module installed and enabled.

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

### Directory structure in /proj/mte/www/html/
http://mte.jpl.nasa.gov should always point to the most up-to-date code. In order to do so, we create a symbolic link and name it as "index.html" in /proj/mte/www/html/ directory, and link that to the latest version of your code. Note the symbolic link must be called "index.html".



