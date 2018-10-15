## Lambda Build and Deploy
### Building the Lambda
Use dotnet publish to publish the lambda to a folder.  Create a ZIP archive containing:   
- the contents of that publish 
- any extra DLLs you used if extending the lambda
- the file AWS/Lambda/act.core.edt.lambda.runtimeconfig.json 
- your tailored custom appsettings.json

### Deploying the Lambda
Use the ZIP deploy for .net framework 2.1 to deploy your lambda.  Ensure that you:
- *EITHER* set the environment variables AURORA_SERVER, AURORA_USER, AURORA_DB, AURORA_PASSWORD 
- *OR* filled out the connection string in your custom appsettings.json

## Website Build and Deploy
### Building the website
Use dotnet publish to publish the website to a folder.  Create a ZIP archive containing:
- a folder called publish with the contents of dotnet publish output
- a folder called .ebextensions witha all of the YAML config files found in AWS/Docker/Extensions
  - either use the PROD or QA folders in AWS/Docker/Extension not both, and ensure you edit them for your VPC, CERT, Subnts and a Custom security group that has access to your aurora server.
- at the root add the files fond in AWS/Docker called Dockerfile and Dockerrun.aws.json

### Deploying the website to AWS Elastic Beanstalk
Use Elastic Beanstalk to deploy a *Single Container Docker* beanstalk, upload your zip file from the build step.  Pick "Configure more options" and ensure its set to load balanced.  Click "Continue"

