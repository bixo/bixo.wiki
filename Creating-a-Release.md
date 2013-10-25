The following documents how a release is created.

This will only be done by committers on the master branch of the Bixo project, and thus will be of
little interest to users.

1. Make sure master is up to date & valid  

    `% cd <path to>/bixo`  
    `% git checkout master`  
    add/commit pending changes  
    `% git pull`  
    resolve any merge issues  
    `% ant test`  
    `% git push`  

2. Temporarily change the version number of the components
 - pom.xml
 - build.properties
 - examples/pom.xml : in addition to changing the version for the component also change the 
   bixo-core artifact version number.
 - examples/build.properties
 - contrib/helpful/pom.xml : in addition to changing the version for the component also change the 
   bixo-core artifact version number.
 - contrib/helpful/build.properties

3. Build the dist  

    `% ant clean-all`  
    `% ant install`  
    `% ant dist`  

4. If all goes well, commit your changes to your local git repository and the remote git repository  

    `% git commit -am "Releasing version x.y.z"`  
    `% git push`

5. Tag the master with the target release version  

    `% git tag -am "Tagging version x.y.z" x.y.z`  
    `% git push --tags`


4. Push the bixo-core jar to conjars  

    `% cp ~/.m2/repository/bixo/bixo-core/x.y.z/bixo-core-x.y.z.pom build/`  
    `% scp -i <key> build/bixo-core-x.y.z.pom build/bixo-core-x.y.z.jar repo@conjars.org:`  

5. Update (reset) the version numbers to be X.Y-SNAPSHOT  
 - pom.xml
 - build.properties
 - examples/pom.xml : in addition to changing the version for the component also change the 
   bixo-core artifact version number.
 - examples/build.properties
 - contrib/helpful/pom.xml : in addition to changing the version for the component also change the 
   bixo-core artifact version number.
 - contrib/helpful/build.properties

6. Push the new version numbers  
    `% git commit -am "Bumping (restoring) version number after release"`  
    `% git push`  

7. Upload the distribution  

  We now provide the distribution via the ScaleUnlimited downloads site.
  - upload build/bixo-dist-x.y.z.tgz to public_html/downloads/bixo/
  - remove the previous release (if minor version change)

8. Update openbixo.org 

    http://openbixo.org/documentation/getting-started/
    * Maven settings, link

8. Send email to list  

9. Future  

  - script the above