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


# Rebasing

To make use of new development of AWT:

```bash
git checkout main
git fetch AWT main
git rebase --onto main last-awt remotes/AWT/main
git rebase HEAD main && git push
git tag -d last-awt && git tag last-awt remotes/AWT/main && git push --tags --force
```
