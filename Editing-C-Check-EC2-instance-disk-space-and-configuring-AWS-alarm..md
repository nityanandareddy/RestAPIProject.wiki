1. Log into an ec2 instance.
2. Execute the following command to install Perl script.
```
    sudo yum install perl-Switch perl-DateTime perl-Sys-Syslog perl-LWP-Protocol-https perl-Digest-SHA -y
```
3. At a command prompt, move to a folder where you want to store the monitoring scripts and run the following command to        download them:
```
      curl http://aws-cloudwatch.s3.amazonaws.com/downloads/CloudWatchMonitoringScripts-1.2.1.zip -O
```
4. Run the following commands to install the monitoring scripts you downloaded:
```
      unzip CloudWatchMonitoringScripts-1.2.1.zip
      rm CloudWatchMonitoringScripts-1.2.1.zip
      cd aws-scripts-mon
      cp awscreds.template awscreds.conf
```
5. Open the awscreds.conf file and paste the AWSAccessKeyId and AWSSecretKey.
      To open file: ``` vi awscreds.conf ```
      To edit: press ‘i’ then paste at the corresponding variables.
      AWSAccessKeyId=my-access-key-id
      AWSSecretKey=my-secret-access-key
6. Execute the following command to register the Cron job to run every 5 minutes.
```   
   Crontab –e
   Press ‘i’
   Paste the following command
   */5 * * * * ~/aws-scripts-mon/mon-put-instance-data.pl --mem-util  --disk-space-util --disk-space-avail --disk-path=/ -   -from-cron
```
To view custom matrix in the AWS console:

7. Open the CloudWatch console at https://console.aws.amazon.com/cloudwatch/.
8. Click on Alarm -> Create Alarm -> Linux system matrix ->Filesystem ->DiskSpaceAvailable -> Next.
9. Enter the corresponding name and description.
10. In the following field, you need to specify the condition based on your requirement. Here I mentioned 0.2(means 200MB).
    Whenever : DiskSpaceAvailable is <=0.2
11. Select the notification list to send the mails.
12. Select the period: This value should be based on how frequently you need to check the disk space.
13. To check cron logs you need to go to /var/log/cron.