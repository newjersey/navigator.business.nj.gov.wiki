# resolving routing between VPCs and serverless things like DynamoDB

First, added to `serverless.ts` to create vpc endpoint

```
VPCEndpointForDynamo: {
  Type: "AWS::EC2::VPCEndpoint",
  Properties: {
    ServiceName: `com.amazonaws.${region}.dynamodb`,
    VpcEndpointType: "Gateway",
    VpcId: vpcId
  },
}
```

then:

- manually added route tables from the VPC → Endpoint console
- go to Route Tables console to find routes → destination pl-xxxx destination
- added it to the Security Group outbound rules using the pl-xxxxxxx destination

resources used:

- [https://aws.amazon.com/blogs/database/how-to-configure-a-private-network-environment-for-amazon-dynamodb-using-vpc-endpoints/](https://aws.amazon.com/blogs/database/how-to-configure-a-private-network-environment-for-amazon-dynamodb-using-vpc-endpoints/)
- [https://cloudwellserved.com/how-to-access-dynamodb-from-aws-lambda/](https://cloudwellserved.com/how-to-access-dynamodb-from-aws-lambda/)
