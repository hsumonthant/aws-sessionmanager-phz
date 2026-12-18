# private_enabled = false ( without private hosted zone)
# instance 01
aws ssm start-session --target i-08c0f4d5f0117a00c
can't access ==== error occured

# VPC Endpoints
ec2_messages" = "vpce-0f6ac42d19162009d
ssm = vpce-0c003b9827453e585
ssm_messages = vpce-001fbeca34ec2ce15

# frontend-ssm-messages-endpoint ( 2 )
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-001fbeca34ec2ce15

# frontend-ec2-messages-endpoint ( 1 )
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-0f6ac42d19162009d

# frontend-ssm-endpoint ( 3 )
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-0c003b9827453e585

#######################################################################################

# private_dns_enabled = true ( without private hosted zone)
# instance 01
aws ssm start-session --target i-08c0f4d5f0117a00c

Starting session with SessionId: hsumonthant-hbya3bt75hx9aatuk457eg9284
$

# VPC_ndpoints
ec2_messages" = "vpce-0f6ac42d19162009d
ssm = vpce-0c003b9827453e585
ssm_messages = vpce-001fbeca34ec2ce15

# forntend-ec2-messages-endpoint
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-0f6ac42d19162009d

# frontend-ssm-messages-endpoint
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-001fbeca34ec2ce15

# frontend-ssm-endpoint
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-0c003b9827453e585

# aws ssm start-session --target i-08c0f4d5f0117a00c
# nslookup ssmmessages.ap-southeast-1.amazonaws.com
# nslookup ec2messages.ap-southeast-1.amazonaws.com
# nslookup ssm.ap-southeast-1.amazonaws.com

###############################################################

# private_dns_enabled = false ( private hosted zone is created )
# can access ssm message without error

# to enter instance 01
aws ssm start-session --target i-08c0f4d5f0117a00c

# VPC Endpoint
"ec2_messages" = "vpce-0f6ac42d19162009d"
"ssm" = "vpce-0c003b9827453e585"
"ssm_messages" = "vpce-001fbeca34ec2ce15"

# nslookup ssmmessages.ap-southeast-1.amazonaws.com

Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   ssmmessages.ap-southeast-1.amazonaws.com
Address: 10.0.255.64
Name:   ssmmessages.ap-southeast-1.amazonaws.com
Address: 10.0.253.120
Name:   ssmmessages.ap-southeast-1.amazonaws.com
Address: 10.0.254.58


# nslookup ec2messages.ap-southeast-1.amazonaws.com

Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   ec2messages.ap-southeast-1.amazonaws.com
Address: 10.0.253.226
Name:   ec2messages.ap-southeast-1.amazonaws.com
Address: 10.0.255.125
Name:   ec2messages.ap-southeast-1.amazonaws.com
Address: 10.0.254.156

# nslookup ssm.ap-southeast-1.amazonaws.com

Server:         127.0.0.53
Address:        127.0.0.53#53

Non-authoritative answer:
Name:   ssm.ap-southeast-1.amazonaws.com
Address: 10.0.254.193
Name:   ssm.ap-southeast-1.amazonaws.com
Address: 10.0.253.40
Name:   ssm.ap-southeast-1.amazonaws.com
Address: 10.0.255.18

#  aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-0f6ac42d19162009d

# aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-001fbeca34ec2ce15

# aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-0c003b9827453e585
