* Install Docker
 * On [Windows](https://docs.docker.com/docker-for-windows/)
 * On [OS X](https://docs.docker.com/engine/installation/mac/)
* Install elastic beanstalk CLI 
 * [Windows](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install-windows.html)
 * [OS X](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install-osx.html)
* Clone this directory `git clone https://github.com/timdownsisarealboy/ASPNetCoreWebAPI.git`
* Enter the cloned directory
* Run `eb init`
 * Use provided credentials
 * Choose `us-east-1 : US East (N. Virginia)`
 * Choose `kalibrate-dotnetcore-example`
 * Choose `y` you are using Docker
 * Choose `1.11.2` as your Docker version
 * Choose `y` you want to set up SSH
 * Choose `aws-eb` as your keypair
* Run `eb local run`
* Visit http://localhost:5000/api/employee 