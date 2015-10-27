#Welcome to the ntpplot wiki!

At the moment, progress and roadmap are tracked with a simple Kanban board at [Taiga NTPPlot Project](https://tree.taiga.io/project/erikkugel-ntpplot/kanban)

##Installation:

Clone repo under /opt:

`git clone https://github.com/erikkugel/ntpplot.git /opt/ntpplot`

Create a folder called /var/log/ntp owned by whichever user runs ntp:

`mkdir -p -v /var/log/ntp`

Include NTP's statistics configuration in /etc/ntp.conf:

`echo "includefile /opt/ntpplot/conf/ntp-stats.conf" >> /etc/ntp.conf`

Symlink cron job configuration under /etc/cron.d:

`ln -v -s -f /opt/ntpplot/conf/cron-ntpplot /etc/cron.d/ntpplot`

Include Apache config in Apache 2.4:

`echo "Include /opt/ntpplot/conf/httpd-ntpplot.conf" >> /etc/httpd/httpd.conf`

Reload NTP and Apache configuration, access the graph directory at [http://localhost/ntpplot](http://localhost/ntpplot)
