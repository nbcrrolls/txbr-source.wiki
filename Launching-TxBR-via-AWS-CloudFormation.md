[aws]: https://aws.amazon.com/
[ec2]: https://aws.amazon.com/ec2/
[m5]: https://aws.amazon.com/ec2/instance-types/m5/
[c5]: https://aws.amazon.com/ec2/instance-types/c5/
[global_infrastructure]: https://aws.amazon.com/about-aws/global-infrastructure/
[cloudformation]: https://aws.amazon.com/cloudformation/
[ssh]: https://en.wikipedia.org/wiki/Secure_Shell
[pricing]: https://aws.amazon.com/ec2/pricing/on-demand/
[ec2keypair]: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html
[ipv4cidr]: https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing
[ipv4]: https://en.wikipedia.org/wiki/IPv4
[stack]: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/stacks.html

This page describes steps to run TxBR via an [AWS][aws] [EC2][ec2] instance via [CloudFormation][cloudformation].

[Disclaimer](Disclaimer)

**WARNING: Running the CloudFormation stack described below will result in EC2 charges ($0.9-$3 per hour runtime)**

## Prerequisites

* [AWS][aws] account
* Ability to launch [m5][m5] or [c5][c5] instances. To check [click here.](Check-and-increase-AWS-EC2-limits)
* A [ssh][ssh] client
* Import or create [AWS key pair][ec2keypair] used to connect to instance via [ssh][ssh]. 
