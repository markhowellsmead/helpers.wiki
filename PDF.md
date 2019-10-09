## Via WKHTMLTOPDF

Get the link for the current version [here](https://wkhtmltopdf.org/downloads.html). For [[WordPress VVV]], you need Linux Ubuntu 14.x (per 18.3.2019).

```bash
sudo apt-get install xfonts-75dpi
wget https://downloads.wkhtmltopdf.org/0.12/0.12.5/wkhtmltox_0.12.5-1.trusty_amd64.deb
sudo dpkg -i wkhtmltox_0.12.5-1.trusty_amd64.deb
wkhtmltopdf http://www.google.com test.pdf
```