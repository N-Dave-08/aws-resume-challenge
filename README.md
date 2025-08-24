# 🚀 AWS Cloud Resume Challenge

A modern, serverless resume website built with AWS services featuring a real-time view counter. This project demonstrates cloud architecture, serverless computing, and full-stack development skills.

## ✨ Features

- **📄 Professional Resume**: Clean, responsive HTML/CSS design
- **👁️ Live View Counter**: Real-time visitor tracking powered by AWS Lambda
- **🌐 Global CDN**: Fast content delivery via CloudFront
- **☁️ Serverless Backend**: No servers to manage or maintain
- **📊 Database Integration**: Persistent view count storage with DynamoDB
- **🔒 Secure**: HTTPS enabled with proper IAM permissions

## 🏗️ Architecture

```
Internet → CloudFront → S3 → Lambda → DynamoDB
                ↓
            IAM (Permissions)
```

### AWS Services Used

- **S3**: Static website hosting
- **CloudFront**: Content delivery network
- **Lambda**: Serverless backend for view counter
- **DynamoDB**: NoSQL database for view count
- **IAM**: Identity and access management

## 🛠️ Prerequisites

- AWS Account with appropriate permissions
- Basic knowledge of AWS services
- Local development environment
- AWS CLI (optional but recommended)

## 📋 Setup Instructions

### 1. S3 Bucket Setup

1. **Create S3 Bucket**
   - Navigate to S3 Console
   - Create bucket with unique name
   - Enable static website hosting
   - Configure bucket policy for public read access

2. **Upload Website Files**
   - Upload `index.html` to your S3 bucket
   - Ensure proper MIME types are set

### 2. CloudFront Distribution

1. **Create Distribution**
   - Origin: Your S3 bucket
   - Viewer protocol policy: Redirect HTTP to HTTPS
   - Default root object: `index.html`

2. **Configure Caching**
   - Set appropriate TTL values
   - Enable compression

### 3. DynamoDB Table

1. **Create Table**
   ```bash
   Table name: resumeviewcount
   Partition key: id (String)
   Sort key: (none)
   ```

2. **Initial Data**
   - Create item with `id: "views"` and `count: 0`

### 4. Lambda Function

1. **Create Function**
   - Runtime: Python 3.x
   - Handler: `lambda_function.lambda_handler`
   - Timeout: 30 seconds
   - Memory: 128 MB

2. **Function Code**
   ```python
   import json
   import boto3
   from decimal import Decimal

   dynamodb = boto3.resource('dynamodb', region_name='us-east-2')
   table = dynamodb.Table("resumeviewcount")

   def decimal_default(obj):
       if isinstance(obj, Decimal):
           return float(obj)

   def lambda_handler(event, context):
       try:
           http_method = event.get("httpMethod") or event.get("requestContext", {}).get("http", {}).get("method")
           
           if http_method == "GET":
               response = table.update_item(
                   Key={'id': 'views'},
                   UpdateExpression="SET #c = if_not_exists(#c, :start) + :inc",
                   ExpressionAttributeNames={"#c": "count"},
                   ExpressionAttributeValues={":inc": 1, ":start": 0},
                   ReturnValues="UPDATED_NEW"
               )
               
               views_count = response['Attributes']['count']
               
               return {
                   'statusCode': 200,
                   'body': json.dumps({'views': views_count}, default=decimal_default)
               }
           
           return {'statusCode': 400, 'body': json.dumps({'error': 'Invalid HTTP method'})}
           
       except Exception as e:
           return {'statusCode': 500, 'body': json.dumps({'error': str(e)})}
   ```

3. **Create Function URL**
   - Enable function URL
   - Set authentication type to "NONE"
   - Copy the generated URL

### 5. IAM Role Setup

1. **Create Execution Role**
   - Trusted entity: AWS service (Lambda)
   - Attach policies:
     - `AWSLambdaBasicExecutionRole` (CloudWatch logs)
     - `AmazonDynamoDBFullAccess` (DynamoDB access)

2. **Attach Role to Lambda**
   - Go to Lambda function configuration
   - Select the created execution role

### 6. Update HTML with Function URL

1. **Modify index.html**
   - Replace the Lambda function URL in the JavaScript code
   - Update the fetch URL to your actual function URL

2. **Upload Updated File**
   - Upload the modified `index.html` to S3
   - CloudFront will automatically serve the updated version

## 🔧 Configuration

### Environment Variables

- **AWS Region**: us-east-2 (default)
- **DynamoDB Table**: resumeviewcount
- **Lambda Timeout**: 30 seconds
- **CloudFront TTL**: 24 hours (default)

### IAM Permissions

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "dynamodb:UpdateItem",
                "dynamodb:GetItem"
            ],
            "Resource": "arn:aws:dynamodb:us-east-2:*:table/resumeviewcount"
        }
    ]
}
```

## 🚀 Deployment

### Manual Deployment

1. **Update HTML file** with your Lambda function URL
2. **Upload to S3** bucket
3. **Invalidate CloudFront cache** (if needed)
4. **Test functionality**

### Automated Deployment (Optional)

Consider using:
- **AWS SAM** for infrastructure as code
- **GitHub Actions** for CI/CD
- **Terraform** for infrastructure management

## 🧪 Testing

### Lambda Function Testing

1. **Use Lambda Console Test**
   - Create test event: `{"httpMethod": "GET"}`
   - Verify response: `{"views": X}`

2. **Test Function URL**
   - Visit your function URL directly
   - Should return current view count

### Website Testing

1. **Visit CloudFront URL**
2. **Check view counter functionality**
3. **Verify DynamoDB updates**
4. **Monitor CloudWatch logs**

## 📊 Monitoring

### CloudWatch Logs

- **Log Group**: `/aws/lambda/myresumeviews`
- **Monitor execution times**
- **Check for errors**

### DynamoDB Metrics

- **Read/Write capacity**
- **Throttling events**
- **Error rates**

## 🔒 Security Considerations

- **HTTPS only** via CloudFront
- **Principle of least privilege** for IAM roles
- **No sensitive data** in client-side code
- **Regular security reviews**

## 💰 Cost Optimization

- **S3**: Pay per GB stored
- **CloudFront**: Pay per GB transferred
- **Lambda**: Pay per 100ms of execution
- **DynamoDB**: Pay per request and storage

## 🐛 Troubleshooting

### Common Issues

1. **403 Access Denied**
   - Check IAM role permissions
   - Verify DynamoDB table access

2. **View Counter Not Updating**
   - Check Lambda function logs
   - Verify DynamoDB table exists
   - Check function URL configuration

3. **Website Not Loading**
   - Verify S3 bucket policy
   - Check CloudFront distribution status
   - Clear browser cache

### Debug Steps

1. **Check CloudWatch logs**
2. **Verify IAM permissions**
3. **Test Lambda function directly**
4. **Check DynamoDB table data**

## 📚 Learning Outcomes

This project demonstrates:

- **Cloud Architecture**: Understanding of AWS services
- **Serverless Development**: Lambda and DynamoDB integration
- **Frontend-Backend Integration**: JavaScript with AWS APIs
- **DevOps Practices**: Infrastructure setup and management
- **Security**: IAM roles and permissions
- **Monitoring**: CloudWatch and logging

## 🤝 Contributing

This is a personal project for the AWS Cloud Resume Challenge. Feel free to use as a reference for your own projects.

## 📄 License

This project is for educational purposes as part of the AWS Cloud Resume Challenge.

## 🙏 Acknowledgments

- **AWS Cloud Resume Challenge** for the project idea
- **AWS Documentation** for service guidance
- **Cloud computing community** for best practices

---

**Built with ❤️ and ☁️ AWS**

*Last updated: August 2025* 