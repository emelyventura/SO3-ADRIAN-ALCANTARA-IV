# SO3-ADRIAN-ALCANTARA-IV

Practica 1
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
sudo mkdir -p /var/www/hola
sudo nano /var/www/hola/index.html
sudo mkdir -p /var/www/datos
sudo nano /var/www/datos/index.html
sudo nano /etc/httpd/conf.d/hola.conf
sudo nano /etc/httpd/conf.d/datos.conf
sudo nano /etc/httpd/conf/httpd.conf
sudo systemctl restart httpd
sudo ss -tuln | grep httpd
http://localhost
http://localhost:8080
-------------------------------------------------
Practica 2
sudo dnf install postfix -y
sudo systemctl start postfix
sudo systemctl enable postfix
sudo systemctl status postfix
sudo dnf install s-nail -y
echo "Nombre: Eely Ventura Matricula: 20241140" | mail -s "MambruSeFueALaGuerra" os3conadrian@gmail.com
mailq
postconf | grep myhostname
--------------------------------------------------------------------------------------------------------
Practica 3
sudo dnf install cups -y
sudo systemctl start cups
sudo systemctl enable cups
sudo systemctl status cups
sudo dnf install cups-pdf -y
sudo systemctl restart cups
lpstat -p
ip addr
sudo nano /etc/cups/cupsd.conf
sudo firewall-cmd --permanent --add-service=ipp
sudo firewall-cmd --reload
sudo ss -tuln | grep 631
cd ~/PDF
ls
