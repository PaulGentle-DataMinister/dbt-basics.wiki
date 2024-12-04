Steps:
1) Create your Databricks workspace
2) Create a group (called "transformer" here) at account level
3) Create a service principal (SP) (called "dbt-training-sp" here) at account level, add it to group above.
4) In "Settings" for workspace, go to "Identity and access" and add group and SP at workspace level.
5) Make sure SP has these permissions:
![image](https://github.com/user-attachments/assets/5b912c66-fadc-4822-b9b4-e1683bc5a742)

