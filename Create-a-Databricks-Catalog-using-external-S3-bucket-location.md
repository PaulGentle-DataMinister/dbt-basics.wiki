Create the Amazon S3 bucket within the [AWS Console](https://eu-west-2.console.aws.amazon.com/).
![image](https://github.com/user-attachments/assets/017ff995-67bc-4666-9eec-dbe98ca203ea)

Create an IAM role that gives access to the bucket via the [IAM section of the console](https://us-east-1.console.aws.amazon.com/iam/home#/roles), using the "Custom Trust Policy" field. This process is explained [here](https://docs.databricks.com/en/connect/unity-catalog/cloud-storage/storage-credentials.html).
![image](https://github.com/user-attachments/assets/855ee632-d6d3-44fa-9570-c027a5f74544)

In the "Custom Trust Policy" box, paste this generic code for now as a placeholder (it'll be changed later on):

{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "AWS": [
        "arn:aws:iam::414351767826:role/unity-catalog-prod-UCMasterRole-14S5ZJVKOTYTL"
      ]
    },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": {
        "sts:ExternalId": "0000"
      }
    }
  }]
}

Create an IAM policy in the same account.
![image](https://github.com/user-attachments/assets/18cbdb48-836a-4819-ab9a-afaf08fa70e0)

![image](https://github.com/user-attachments/assets/a34d98c0-1b3c-4ae3-ae1f-1ea418682009)

Optional step to "Create an IAM policy for file events in the same account as the S3 bucket" as described [here](https://docs.databricks.com/en/connect/unity-catalog/cloud-storage/storage-credentials.html)

Add both policies to the IAM role:
![image](https://github.com/user-attachments/assets/3b6ad96e-5fdd-42ce-8321-f5f26cf9e8b3)

In the Databricks workspace, go to the "Catalog" section and create a new credential, using the IAM role created above:
![image](https://github.com/user-attachments/assets/aef0098d-bf78-4331-b744-f5778f4a16ae)

Note these details, as we'll need them in the next step:
![image](https://github.com/user-attachments/assets/7a4835d1-a954-4f87-a3a4-4761e164052b)

Go back to the trust policy for the IAM role and edit details to include the IAM role details / External ID above:
![image](https://github.com/user-attachments/assets/933474bd-10d9-4a28-918e-4892cf95ec76)

Back in the Databricks workspace, you can "validate configuration" for the credentail:
![image](https://github.com/user-attachments/assets/3d9fd4e5-987f-4c05-b6fd-c8d45cc120a7)

Create a new external location

![image](https://github.com/user-attachments/assets/62afafe5-5e59-40e5-b1f0-7e664dbf6df3)

![image](https://github.com/user-attachments/assets/41ed47cd-f342-44a6-b3af-2a16f623751d)

Create a Catalog using the new external location in the Databricks SQL Editor:
![image](https://github.com/user-attachments/assets/7f47f98d-2330-44a4-95be-daad52b17082)




