Answer the following:
What is needed to authorize your EC2 to retrieve secrets from the AWS Secret Manager?
Derive the IAM policy (i.e. JSON)?
Using the secret name prod/cart-service/credentials, derive a sensible ARN as the specific resource for access

1) Attach an IAM role (instance profile) to the EC2 instance that allows it to call Secrets Manager 
a) Trust Policy for EC2
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}

b) Permissions Policy
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadSpecificSecret",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:us-east-1:255945442255:secret:prod/cart-service/credentials-*",
      "Condition": {
        "ForAnyValue:StringEquals": { "secretsmanager:VersionStage": "AWSCURRENT" }
      }
    }
  ]
}
            
2) The Requested ARN
arn:aws:secretsmanager:us-east-1:255945442255:secret:prod/cart-service/credentials-*
