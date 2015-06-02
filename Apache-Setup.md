   Alias /plugin/ "/var/lib/koha/instancename/plugins/"
   <Location "/plugin/">
     Options ExecCGI
     AddHandler cgi-script .pl
     AllowOverride All
     Require all granted
   </Location>

for Ubuntu
Thanks to Robin Sheat