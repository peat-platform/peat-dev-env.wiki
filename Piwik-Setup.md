After running `vagrant up` Piwik can be accessed at `http://dev.openi-ict.eu:8888/piwik`. If this is the first time accessing it you will see the screen below and some additional setup is required.

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%201.png)

After clicking `next` you get a system health check. Everything should be green and you can just ignore the warning re `curl` and the one-click update.

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%202.png)

Then fill out the Piwik MySQL table details. These are set during the provisioning step and the default for the dev-env is `login = piwik`, `password = password`, and `database name = piwik`

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%203.png)

Piwik then sets up various tables under the `piwik` database

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%204.png)

You then need to specify superuser access, e.g. `super user login = admin` and `password = password`

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%205.png)

You then need to specify the website for the superuser, but since this will not be used again you can just use the following

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%206.png)

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%207.png)

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%208.png)

After clicking `next` on the previous screens the setup is complete and you are presented with the following login screen. The details are those specified earlier, e.g. `admin` and `password`

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%209.png)

Below is the default dashboard layout

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%2010.png)

To use the OPENi plugins you need to go to the top-right corner and `Settings -> Plugins` and activate these

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%2012.png)

Then you can configure the dashboard layout accordingly

![](https://github.com/OPENi-ict/openi-dev-env/blob/master/docs/images/Piwik%2013.png)