# Configuring qbank with Apache
This page walks through how we configure `qbank` to work with `mod_wsgi` and Apache 2.4. You should be able to set up `qbank` similarly with other configurations, like `uwsgi` and `nginx`, but you will have to figure out the details.

## qbank Code
Instead of using the code on the `master` branch, you can use the code on the `feature/cs/ec2` branch. There are two main changes in `main.py`:

1. [Remove the SSL certificate configuration](https://github.com/CLIxIndia-Dev/qbank-lite/blob/feature/cs/ec2/main.py#L21-L22).
2. [How the app gets initialized](https://github.com/CLIxIndia-Dev/qbank-lite/blob/feature/cs/ec2/main.py#L61).

## Apache Config
We basically follow the examples given in the `web.py` documentation, [here](http://webpy.org/cookbook/mod_wsgi-apache-ubuntu). The relevant parts of our config are below, for reference:

```
		WSGIScriptAlias / /var/www/webapps/qbank-lite/main.py/
		AddType text/html .py
		<Directory /var/www/webapps/qbank-lite>
			Options Indexes FollowSymLinks Includes ExecCGI
			AllowOverride All
			Order deny,allow
			Allow from all
		</Directory>
```

## Other Web Servers
You can try the [documentation](http://webpy.org/cookbook/) provided on the `web.py` site.