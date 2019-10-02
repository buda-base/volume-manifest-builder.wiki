# Progress
so I had volume manifest tool originally implemented as a service on an AWS AMI. This proved ungainly to update, although its runtime model could be very flexible. See [v-m-t service](https://github.com/buda-base/volume-manifest-tool/tree/master/service)
# Project goals
## Sample Lambda
We would like to exploit AWS Lambdas more in our processing. This could be a sample.
## Updatable volume-manifest-tool
We would like a simple deployment path for a cloud based v-m-t. Right now, the instance based version is easy to call, once it has been installed. See this fragment of `sync2archive.sh`:

```bash
aws s3 cp $worklistFile $manifestProcessingURL | tee -a $awsLogFile
aws ec2 run-instances --launch-template LaunchTemplateId=lt-0291d00e28fefc2bc | tee -a $awsLogFile
```
This simply copies a file to well known s3 location and launches an ec2 instance to read the file.
It might be desirable to pass the operand location as an argument (or even pass the list of arguments to the runtime. This is not  easy with LaunchInstance, it may be easier as a lambda.
# Alternatives considered
The processing of `volume-manifest-tool` is not inherently restricted to being run on AWS resources. The basic process is very simple:
- read a list of work RIDs
- open the directory of derivative images
- open each image in PIL and extract some graphics information
- write the size to the output, and any errors to a log.

If we strip out the AWS dependencies, there's not much left.

