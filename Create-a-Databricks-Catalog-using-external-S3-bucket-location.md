Create the Amazon S3 bucket within the [AWS Console](https://eu-west-2.console.aws.amazon.com/).
![image](https://github.com/user-attachments/assets/017ff995-67bc-4666-9eec-dbe98ca203ea)

Create an IAM role that gives access to the bucket via the [IAM section of the console](https://us-east-1.console.aws.amazon.com/iam/home#/roles), using the "Custom Trust Policy" field.
![image](https://github.com/user-attachments/assets/855ee632-d6d3-44fa-9570-c027a5f74544)

In the "Custom Trust Policy" box, paste this generic code for now as a placeholder (it'll be changed later on):
`{`
  `"Version": "2012-10-17",`
  `"Statement": [{`
    `"Effect": "Allow",`
    `"Principal": {`
      `"AWS": [`
        `"arn:aws:iam::414351767826:role/unity-catalog-prod-UCMasterRole-14S5ZJVKOTYTL"`
      `]`
    `},`
    `"Action": "sts:AssumeRole",`
    `"Condition": {`
      `"StringEquals": {`
        `"sts:ExternalId": "0000"`
      `}`
    `}`
  `}]`
`}`
