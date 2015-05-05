The following documents how a release is created.

This will only be done by committers of the Bixo project, and thus will be of little interest to users.

1. Make sure master is up to date & valid  

    `% cd <path to>/bixo`  
    `% git checkout master`  
        add/commit pending changes  
    `% git pull`  
        resolve any merge issues  
    `% ant test`  
    `% git push`

1. Take one of two paths, depending on whether this is a new minor version or not  

    + If this is a new minor version, then create a branch for it  
        `% git checkout -b version-0.9`  

    + If this is a bug fix release, then switch to the minor version branch and merge in all changes from master  
        `% git checkout version-0.9`  
        `% git merge master`  

1. Edit version numbers of the components (e.g. 0.9.2 without any SNAPSHOT)  

    `% bbedit pom.xml`  
    `% bbedit build.properties`  
    `% bbedit examples/pom.xml` : in addition to changing the version for the component also change the 
   bixo-core artifact version number.  
    `% bbedit examples/build.properties`  
    `% bbedit tools/pom.xml` : in addition to changing the version for the component also change the bixo-core artifact version number.  
    `% bbedit tools/build.properties`  
    `% bbedit contrib/helpful/pom.xml` : in addition to changing the version for the component also change the bixo-core artifact version number.  
    `% bbedit contrib/helpful/build.properties`  

1. Build the dist  

    `% ant clean-all`  
    `% ant install`  
    `% ant dist`  

1. If all goes well, commit your changes to your local git repository and the remote git repository  

    `% git commit -am "Releasing version 0.9.2"`  
    `% git push -u origin version-0.9`

1. Push the bixo-core jar to conjars  

    `% scp -i <key> pom.xml build/bixo-core-0.9.2.jar repo@conjars.org:`  

1. Test the uploaded jar [optional]  
    `% rm -rf ~/.m2/repository/bixo/bixo-core/0.9.2`  
     build and verify the examples

1. Tag the release  
    `% git tag -am "Tagging version 0.9.2" 0.9.2`  
    `% git push --tags`  

1. Update (reset) the version numbers  
    + If you created a new minor version (e.g., 0.9)  
        + Bump the version to the next one (e.g., 0.10-SNAPSHOT)  
        `% git checkout master`  
        `bbedit pom.xml`  
        `% bbedit build.properties`  
        `% bbedit examples/pom.xml` : in addition to changing the version for the component also change the bixo-core artifact version number.  
        `% bbedit examples/build.properties`  
        `% bbedit tools/pom.xml` : in addition to changing the version for the component also change the bixo-core artifact version number.  
        `% bbedit tools/build.properties`
        `% bbedit contrib/helpful/pom.xml` : in addition to changing the version for the component also change the bixo-core artifact version number.  
        `% bbedit contrib/helpful/build.properties`

        + Push the new version numbers  
        `% git commit -am "Bumping minor version number after creating branch from previous one"`  
        `% git push`  

    + If you were releasing from a branch (e.g. 0.9.2)  
        + Revert the version (e.g. back to 0.9-SNAPSHOT)  
        `% bbedit pom.xml`  
        `% bbedit build.properties`  
        `% bbedit examples/pom.xml` : in addition to changing the version for the component also change the bixo-core artifact version number.  
        `% bbedit examples/build.properties`  
        `% bbedit tools/pom.xml` : in addition to changing the version for the component also change the bixo-core artifact version number.  
        `% bbedit tools/build.properties`

        + Push the new minor version number  
        `￼% git commit -am "Reverting to SNAPSHOT version number after ￼releasing from branch"`  
        `￼% git push`  

1. Upload the distribution  

  We now provide the distribution via the ScaleUnlimited downloads site.
  - upload build/bixo-dist-x.y.z.tgz to public_html/downloads/bixo/
  - remove the previous release (if minor version change)

1. Update openbixo.org 

    http://openbixo.org/documentation/getting-started/
    * Maven settings, link

1. Send email to list  

1. Future  

  - script the above