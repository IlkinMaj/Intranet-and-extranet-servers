//Config File for Extranet
<VirtualHost *:PORT>
    ServerName //Server's domain name or IP
    DocumentRoot "//The folder that contains extranet folders"
    <Directory "//The folder that contains extranet folders">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>


//Config File for Intranet
<VirtualHost *:PORT>
    ServerName //Server's local ip 
    DocumentRoot "///The folder that contains intranet folders"
    <Directory "//The folder that contains intranet folders">
        AllowOverride All
        Require local or your VPN
    </Directory>
</VirtualHost>


//Configuration for XAMPP
<Directory "//The folder that contains intranet folders">
    AllowOverride All
    Require local or your VPN
    ErrorDocument 403 /error/XAMPP_FORBIDDEN
</Directory>



