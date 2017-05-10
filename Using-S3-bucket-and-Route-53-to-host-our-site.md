# Deployment
## Learning how to deploy using AWS
I have been looking for a way to deploy our site using AWS and these are the resource(s) I had used:
1. http://docs.aws.amazon.com/AmazonS3/latest/dev/website-hosting-custom-domain-walkthrough.html

## How to deploy
1. Run `yarn run generate` to generate static html file (Refer to this guide for dynamic routing file generation https://nuxtjs.org/api/configuration-generate)

2. Login to Kong's AWS account
3. Go to S3 management console (https://console.aws.amazon.com/s3/buckets/) and search for `vkdevmy.com` bucket
4. Upload the generated `.html` files to the bucket. It will be in the `dist` folder of the project directory