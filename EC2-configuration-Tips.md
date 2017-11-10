###Shell script to set Amazon EC2 hostname from tags

```bash
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

export AWS_ACCESS_KEY=AKIAJDPGNGKOWTVRNNOA
export AWS_SECRET_KEY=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

hostname=`ec2-describe-tags --filter "resource-type=instance" --filter "resource-id=$(ec2-metadata -i | cut -d ' ' -f2)" --filter "key=Name" | cut -f5`

# User specific aliases and functions
PS1='[\u@\033[01;31m '$hostname' \033[00m \W]\$'
```

```png
login as: ec2-user
Authenticating with public key "imported-openssh-key"
Last login: Thu Feb  9 01:29:38 2017 from 96-91-150-70-static.hfc.comcastbusiness.net

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-ami/2012.09-release-notes/
Amazon Linux version 2016.09 is available.
[ec2-user@ dev  ~]$

```
