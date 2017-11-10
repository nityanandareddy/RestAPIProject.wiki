dnsupdate_vpc.sh
```

#!/bin/bash
set PATH=/usr/local/sbin:/sbin:/bin:/usr/sbin:/usr/bin:/opt/aws/bin:/root/bin
set root=`dirname $0`

export EC2_HOME=/usr/local/aws/ec2-api-tools-1.6.8.0
#setenv EC2_CERT $root/ec2_x509_cert.pem
#setenv EC2_PRIVATE_KEY $root/ec2_x509_private.pem
export AWS_ACCESS_KEY_ID=AKIAJWSMFKVWMSGJOJ5Q
export AWS_SECRET_ACCESS_KEY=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

ec2-describe-instances --aws-access-key $AWS_ACCESS_KEY_ID --aws-secret-key $AWS_SECRET_ACCESS_KEY --filter "instance-state-code=16" --filter "vpc-id=*" | perl -ne '/^NICASSOCIATION\s+(([0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}))/ and do { $ip = $1; };/^TAG.+\sName\s+(\S+)/ and print "$1 $ip\n"' | perl -ane 'print "$F[0].ec2 A $F[1] --replace\n"' | xargs -n 4 /usr/bin/cli53 rrcreate -x 60 liftcloud.com


```

dnsupdate_ec2classic.sh
```

#!/bin/bash
set PATH=/usr/local/sbin:/sbin:/bin:/usr/sbin:/usr/bin:/opt/aws/bin:/root/bin
set root=`dirname $0`

export EC2_HOME=/usr/local/aws/ec2-api-tools-1.6.8.0
#setenv EC2_CERT $root/ec2_x509_cert.pem
#setenv EC2_PRIVATE_KEY $root/ec2_x509_private.pem
export AWS_ACCESS_KEY_ID=AKIAJWSMFKVWMSGJOJ5Q
export AWS_SECRET_ACCESS_KEY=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

#ec2-describe-instances --aws-access-key $AWS_ACCESS_KEY_ID --aws-secret-key $AWS_SECRET_ACCESS_KEY --filter "instance-state-code=16" --filter "tag:home=ec2classic" | perl -ne '/^INSTANCE\s+(i-\S+).*?(\S+\.amazonaws\.com)/ and do { $dns = $2; };/^TAG.+\sName\s+(\S+)/ and print "$1 $dns\n"' | perl -ane 'print "$F[0].ec2 CNAME $F[1] --replace\n"' | xargs -n 4 /usr/bin/cli53 rrcreate -x 60 liftcloud.com

ec2-describe-instances --aws-access-key $AWS_ACCESS_KEY_ID --aws-secret-key $AWS_SECRET_ACCESS_KEY --filter "instance-state-code=16" | perl -ne '/^INSTANCE.+\smonitoring-\S+\s+(\S+)/ and do { $dns = $1; };/^TAG.+\sName\s+(\S+)/ and print "$1 $dns\n"' | perl -ane 'print "$F[0].ec2 A $F[1] --replace\n"' | xargs -n 4 /usr/bin/cli53 rrcreate -x 60 liftcloud.com

ec2-describe-instances --aws-access-key $AWS_ACCESS_KEY_ID --aws-secret-key $AWS_SECRET_ACCESS_KEY --filter "instance-state-code=16" --filter "tag:MakePublic=1" | perl -ne '/^INSTANCE\s+(i-\S+).*?(\S+\.amazonaws\.com)/ and do { $dns = $2; };/^TAG.+\sName\s+(\S+)/ and print "$1 $dns\n"' | perl -ane 'print "$F[0].ec2 CNAME $F[1] --replace\n"' | xargs -n 4 /usr/bin/cli53 rrcreate -x 60 liftck.com


```
