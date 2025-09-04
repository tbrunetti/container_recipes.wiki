Sometimes the renv lock file fails with the following error (replace package and version with failed package and version):  
```
Warning: failed to find source for 'scDD 1.32.0' in package repositories
#21 373.1 Warning: error downloading 'https://cloud.r-project.org/src/contrib/Archive/scDD/scDD_1.32.0.tar.gz' [error code 22]
#21 373.1 Warning: error downloading 'https://cloud.r-project.org/src/contrib/Archive/scDD/scDD_1.32.0.tar.gz' [error code 22]
```

This is generally due to one of two things:  
1.  First check if the URL listed exists. If navigating to the URL downloads the package, then it is often a bandwidth issue and call the build command again.  
2.  If the URL does not exist (404 not found), then often times this is due to the package pulling the wrong repo due to a known error with renv and bioconductor.  If you open the renv file and `grep` for the package name, you may see an entry in the JSON that looks something similar to this:  

```
"Package": "scDD",
      "Version": "1.32.0",
      "Source": "bioc_xgit",
```

The culprit is the "Source" being listed as `bioc_xgit`.  To make this entry work, go into the lock file and replace the entire entry to look like this:
```
"Package": "scDD",
      "Version": "1.32.0",
      "Source": "Bioconductor",
      "Repository": "Bioconductor"
```
Save this and rebuild the container.  This will automatically have `renv` go to bioconductor to pull the correct version of the software. 
