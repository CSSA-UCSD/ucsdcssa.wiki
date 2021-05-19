Welcome to the ucsdcssa wiki!

# Table Of Contents
* [Editing Events](https://github.com/CSSA-UCSD/ucsdcssa/wiki/Editing-Events)
<hr>

# Basics

Running Locally
```
yarn start
```

Add Changes
```
git add .
```

Commit Changes
```
git commit -m "commit message"
```

Push Changes
```
git push origin master
```

Deploying new changes to the website
```
npm run deploy
```


# Editing Content
All content edits will be in the `src/components/data` file.

# Security Alerts
If you run into security bot alerts:
1. `npm audit`
2. `npm audit fix`

OR

1. `yarn add <name of package>`
2. delete `package-lock.json`
3. `npm install`
