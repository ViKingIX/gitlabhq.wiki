From Marcel Steves on the [gitlab google group](https://groups.google.com/forum/#!msg/gitlabhq/EsrO-FGsr2c/A2epjRSuZz4J)

> Okay I found a real simple solution, but beware you need to do it after each update and so on, and it isn't the "supported" way I think.
> But I want to use the Omnibus packages and don't to install all requirements like ruby to run GitLab.


> 1. Edit /etc/gitlab/gitlab.rb for mysql database

> 2. ```apt-get install libmysqlclient-dev```<br />
> ```gitlab-ctl reconfigure```<br />
> ```cd /opt/gitlab/embedded/bin/```<br />
> ```./gem install -i /opt/gitlab/embedded/service/gem/ruby/2.0.0 mysql2 -v0.3.11```<br />
>    Fetching: mysql2-0.3.11.gem (100%)<br />
>    Building native extensions.  This could take a while...<br />
>    Successfully installed mysql2-0.3.11<br />
>    Parsing documentation for mysql2-0.3.11<br />
>    unable to convert "\x80" from ASCII-8BIT to UTF-8 for ../../extensions/x86_64-linux/2.0.0/mysql2-0.3.11 /mysql2/mysql2.so, skipping<br />
>    unable to convert "\x80" from ASCII-8BIT to UTF-8 for lib/mysql2/mysql2.so, skipping<br />
>    Installing ri documentation for mysql2-0.3.11<br />
>    1 gem installed<br />
> <br />
> (You can ignore the error or run gem install with --no-ri or update rdoc)<br />

> 3. Edit file /opt/gitlab/embedded/service/gitlab-rails/.bundle/config and change mysql to postgres.<br />
>    BUNDLE_WITHOUT: development:test:postgres

> 4. Run ```gitlab-rake gitlab:setup```

> I hope it helps other people, too, and I would be happy if it can be added to the CE packages too.