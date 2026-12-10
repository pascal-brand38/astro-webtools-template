# Astro Webtools Template - AWT

## Usage

### Initialization

* Browse to [https://github.com/pascal-brand38/astro-webtools-template](astro-webtools-template)
* Click on `Use this template`, and create your new repo.
* Clone it locally: `git clone git@github.com:pascal-brand38/XXX.git`


```bash
cd XXX
git remote add AWT git@github.com:pascal-brand38/astro-webtools-template.git
git fetch AWT
git tag last-awt remotes/AWT/main
git push --tags
pnpm install
```

### Rebasing

To make use of new development of AWT:

```bash
git checkout main
git fetch AWT main
git rebase --onto main last-awt remotes/AWT/main
git rebase HEAD main && git push
git tag -d last-awt && git tag last-awt remotes/AWT/main && git push --tags --force
```

## Testing

### Browsers

Test on chrome, firefox, edge.

To test on Safari (Apple) without an apple device, you may test on webkit using playwright:
```bash
npm install -g playwright
npx playwright install
npx playwright wk
```

Testing on real devices:
* [Browserling](https://www.browserling.com/)

### Apache server

Cf. https://www.youtube.com/watch?v=3EAj9tsXLFU and https://www.youtube.com/watch?v=j-sB_6eRFck

* Install Php 8 for windows:
  * At https://windows.php.net/download/, install VS17 x64 **Thread Safe** zip file.
  * Extract in C:\php
  * Add C:\php to the ```PATH``` windows environment variable, and ```.bashrc```
* Install smtpd (cf. https://httpd.apache.org/mod_smtpd/install.html)
  ```
  cd /c/tmp
  svn checkout https://svn.apache.org/repos/asf/httpd/mod_smtpd/trunk mod_smtpd
  ```
* Install Apache:
  * From https://httpd.apache.org/, and then ```a number of third party vendors```, and
  install ```Apache Lounge```
  * Copy ```Apache24``` to the root of ```C:\```
  * Edit ```C:\Apache24\conf\httpd.conf``` and fix the following:
    * uncomment LoadModule of modules/mod_headers.so and modules/mod_rewrite.so
    * in ```<Directory "${SRVROOT}/htdocs">```, set AllowOverride to All instead of None
    * add at the end of the file:
```
AddHandler application/x-httpd-php .php
AddType application/x-httpd-php .php .html
LoadModule php_module "C:/php/php8apache2_4.dll"
PHPIniDir "C:/php"
DirectoryIndex index.php
```

And then run the apache server using```/c/Apache24/bin/httpd.exe```

Compile and copy the astro website:
```
npm run build
cp -r www/. /c/Apache24/htdocs
```

### Tools

* [YellowTools](https://yellowlab.tools/). To test on local:
```bash
cd ~/dev/3rdparties/YellowLabTools-server
node bin/server.js
Open in chrome localhost:8383
```

* [GTMetrix](https://gtmetrix.com/)
* [Pingdom](https://tools.pingdom.com/)
* [SemRush](https://www.semrush.com/siteaudit/)
* [Enrich testing - Micro data](https://developers.google.com/search/docs/appearance/structured-data?hl=fr)
  * https://search.google.com/test/rich-results?hl=fr
  * https://validator.schema.org/
* [Open Graph testing](https://www.opengraph.xyz/)
* [Sitemap Validation](https://www.xml-sitemaps.com/)
* [url-link-checker](https://github.com/pascal-brand38/url-link-checker)

### Analytics

* add sitemap.xml in
  * [Google Search Console](https://search.google.com/search-console/about)
  * [Bing Webmaster](https://www.bing.com/webmasters)
  * check robots.txt correctly links to sitemap.xml

## Development

### SVG

* use ```inkscape``` to modify the created svg file
* [pngtosvg](https://pngtosvg.com/)
* [svgomg](https://svgomg.net/) to optimize the svg size
* more optimization with ```svgo favicon.svg``` once svg is install
  using ```npm install -g svgo```


# Rebasing

To make use of new development of AWT:

```bash
git checkout main
git fetch AWT main
git rebase --onto main last-awt remotes/AWT/main
git rebase HEAD main && git push
git tag -d last-awt && git tag last-awt remotes/AWT/main && git push --tags --force
```
