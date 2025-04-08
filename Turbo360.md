Work in Progress

# Steps
Assuming you have already set up a Turbo360 account...

1. `git clone https://github.com/Vertex-Labs/netcreate-itest-turbo360.git`
2. `cd netcreate-itest-turbo360`
3. `git checkout turbo360-web-host`
4. `nvm use`
5. `npm ci`
6. Make sure it runs: `./nc.js --dataset=demo`
7. `npm run package-turbo360`
8. Deploy: `npm run deploy-turbo360`
9. Select the existing instance to deploy to.
10. Get the URL from the portal: [https://portal.turbo360.co/](https://portal.turbo360.co/)

# Tips

* Instructions for MEME can be found here: [PR #91](https://github.com/theRAPTLab/meme-2023/pull/91)
  [ReadMe](https://github.com/theRAPTLab/meme-2023/blob/4850de881b91568b89184dd15bef4dbfdf654ce7/README-Turbo360.md)
* The `npm run package-turbo360` script basically does a `npm run package` first, and then the deploy script copies the `/public` folder to the `/dist/public` folder, then `npm run deploy-turbo360` uploads the files to Turbo360.
* To look up the name of the project, go to the console and type `NC_CONFIG`.  This will spit out the name of project file: 
```
{dataset: 'demo', port: '3000', googlea: '0'}
```



# NOTES WIP
- [ ] Project database files are in `/app-data/` -- these are the files that will be deployed.
   - [ ] So to update that you have to run `npm run package`
   - [ ] How do you define which project is active?  Use `/.nc.js` ?  does `netcreate-config.js` show the right project?
- [ ] Does this always start with a blank db?  And you have to import data?