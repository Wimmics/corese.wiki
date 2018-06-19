# [[User documentation on corese-server|corese-server]]
# Deployment on corese.inria.fr

## corese.inria.fr service 

### start and stop 

    
    $ ssh corese.inria.fr # Ildap login/passwords 
    $ sudo systemctl start corese # Start the server corese.inria.fr
    $ sudo systemctl stop corese  # Stop the server corese.inria.fr
    
Note that as any service, the server is launched as *`root`* user which makes the host very vulnerable to any security breach in the jvm or in the corese program.

### configuration
  * The configuration file for the service can be found at `/usr/lib/systemd/system/corese.service`
  * Note the rights:

$ ls -la /usr/lib/systemd/system/corese.service
-rw-r----- 1 root root 417 Apr 25 17:15 /usr/lib/systemd/system/corese.service
   
[[Build and install a certificate for https://corese.inria.fr|https://partage.inria.fr/share/page/site/corese-cert/document-details?nodeRef=workspace://SpacesStore/200b54ec-190a-41dd-9fcc-c10602df5a2c]]

