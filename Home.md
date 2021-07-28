# TASK:
## Setup CI/CD process:
1)Github Actions: for each push to **master**,  build the website and deploy it to AWS S3 + Cloudfront.

S3+Cloudfront must be created and updated by IaC: AWS CDK or Pulumi.

To make sure that Contentful CMS is connected properly - please add custom texts/images to the deployed website. 