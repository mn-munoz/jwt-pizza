# 💡 Curiosity Report: CloudFormation stacks templates: A more in-depth experimentation/explanation
<br>

## Introduction
During class we briefly talked about infrastructure as code. A way to automatize the resources used in an application environment. This emphazises the attribute of "automatization" that we are trying to learn and strive for in classes. While investigating this topic outside of class I encountered [an interesting video](https://www.youtube.com/watch?v=zWw2wuiKd5o) discussing more about this exact topic. While watching this, I learned about two main ways infrastructure as code is written: imperative, which is defining each resource through scripts and passing in exactly what we want the infrastructure to do, or declarative, which is describing how the final infrastructure should *look like.*

From those two definitions I would argue that the way that we learned in class is through a declaritive approach. 

Why? As described in the video referenced above, a declarative approach states what the final state of the infrastructure will be, and let the provider handle the rest. This is exactly what we are doing when we were creating our stack in CloudFormation. 

When creating our CloudFormation Stack, we used a template that helped us define what the resources should look like. We learned how to understand a template, but not really how to create one specifically. 

Throughout this curiosity report, I will be discussing more in depth about the creation of a stack, specifically in how a template is created. 

## Creating the Stack

When creating a stack, the first thing that is being asked of us is how we want to prepare the template. Here, we have two different options: choosing an existing template, or use template studio. 

![AWS Create Stack Prequequisite](/curosityReportAssets/createStack.png)

Since the purpose of this curiosity report is to explore how to create a template, we will choose the "Choose an existing template". After this, AWS asks which template, and I'll choose "Upload a template file". 

This, is where the fun starts. 

## Defining the template

We can define a template in two ways: JSON or YAML. In this case I will choose YAML since it is easier to read. 

### Structure of a Template

According to the official doccumentation of AWS, a template structure follows the following format: 

```
---
AWSTemplateFormatVersion: version date

Description:
  String

Metadata:
  template metadata

Parameters:
  set of parameters

Rules:
  set of rules

Mappings:
  set of mappings

Conditions:
  set of conditions

Transform:
  set of transforms

Resources:
  set of resources

Outputs:
  set of outputs

```
NOTE: The only requried field in a template is the Resources section. All other fields are optional, although adding some of them, such as the template version and the description, might be helpful in terms of documentation, such as the description and AWSTemplateFormatVersion. 

## Resources Section

Now, defining a resource can be confising. Specially because each resource configuration changes depending on the resource. Well, while studying different resources and templates I saw the following pattern. A resource has three main parts: 

A resource name, a type, and its properties. 

In a Yaml file, it would look something like this:

```
Resources:
  ResourceName:
    Type: Type::of::resource
    Properties:
      ...
  ...
```

  Now, AWS has a VAST number of resources, so it can be confusing to know what to type in the type field. Fortunately, the Type field follows a fairly simple pattern.

  `service-provider::service-name::data-type-name`

  For example, if we wanted to create an S3 Bucket, the Type field would contain the following: AWS::S3::Bucket

  AWS is the service-provier, the name of the service is S3, and the data type name is Bucket. 

Now comes what I think is the hardest part of creating a template is figuring out which properties need to be defined in the template. There are so many and it depends on the service. Well, while investigating the topic I went to the most obvious place but that a lot of programmers (or at least me. I know, shame on me) dread: documentation docs. Yes, AWS has written documentation of their services, and it is honestly not that bad. 

https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html

This wonderful website contains the relevant information and the properties of each of the services with a description of what each property does, the datatypes, and if it is required. 

Even then, sometimes it is hard to decide which properties to add and which ones not to add. It is overwhelming as every service has a lot of different things that can be configured. Now, in order to do this, you would need a basic idea of what the service does, the default values, and how it works. Which, if you are doing the infrastructure of your code correctly, this should not be an issue. As I studied the documentation and the templates I ended up with a simple way to see which properties would be appropriate. 

What I need and exceptions to the rule. 

What do I mean by that? 

Add what you absolutely need. For example, if you are creating an S3 Bucket, even though is required, would I need a name? Yes, at least that is what I think. Specially when the infrastructure uses more than one Bucket or you have more than one Bucket in AWS.

Now when I say exceptions to the rule, is things that go outsite of the defaults when creating a service. Comming back to the bucket example, by default it blocks public access. So, if I NEEDED public access, I would mention that in my properties field. 

# Putting it into practice. 

Now, I will be creating a template for something relatively simple: infrastructure necessary to handle login and register functionality. While investigating this, I encounter the AWS service Cognito that manages user authentication, users, and overall it is a service that can help us worry less about that aspect inside the code and offhand it to another service. I want to experiment with it for a future passion project, so I will be going with that in my template. 

For this project I needed an S3 Bucket, however because it is the profile picture of users, I would have to enable public access, so that is what I did. I also had to figure out how to set up cognito, and for that, I will admit, used claude in order to understand more or less how to navigate with that. 

I defined a user pool, the user pool client, again, the profile picture bucket, Identity pools, an IAM role, and the identity pool roles. 

At the end, I ended up with the following template: 

```
AWSTemplateFormatVersion: "2010-09-09"

Description:
  Basic register/login with Amazon Cognito, plus private S3 storage
  for each user's profile picture.

Resources:
  UserPool:
    Type: AWS::Cognito::UserPool
    Properties:
      UserPoolName: !Sub "${AppName}-users"
      UsernameAttributes:
        - email
      AutoVerifiedAttributes:
        - email
      Policies:
        PasswordPolicy:
          MinimumLength: 8
          RequireLowercase: true
          RequireUppercase: true
          RequireNumbers: true
          RequireSymbols: false
      Schema:
        - Name: email
          AttributeDataType: String
          Required: true
          Mutable: true
        - Name: name
          AttributeDataType: String
          Required: false
          Mutable: true
        - Name: picture
          AttributeDataType: String
          Required: false
          Mutable: true

  UserPoolClient:
    Type: AWS::Cognito::UserPoolClient
    Properties:
      ClientName: !Sub "${AppName}-web-client"
      UserPoolId: !Ref UserPool
      GenerateSecret: false
      ExplicitAuthFlows:
        - ALLOW_USER_SRP_AUTH
        - ALLOW_USER_PASSWORD_AUTH
        - ALLOW_REFRESH_TOKEN_AUTH
      PreventUserExistenceErrors: ENABLED
      ReadAttributes: [email, name, picture]
      WriteAttributes: [email, name, picture]

  ProfilePictureBucket:
    Type: AWS::S3::Bucket
    Properties:
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      CorsConfiguration:
        CorsRules:
          - AllowedOrigins: [!Ref FrontendOrigin]
            AllowedMethods: [GET, PUT, DELETE]
            AllowedHeaders: ["*"]
            MaxAge: 3000

  IdentityPool:
    Type: AWS::Cognito::IdentityPool
    Properties:
      IdentityPoolName: !Sub "${AppName}_identities"
      AllowUnauthenticatedIdentities: false
      CognitoIdentityProviders:
        - ClientId: !Ref UserPoolClient
          ProviderName: !GetAtt UserPool.ProviderName

  AuthenticatedUserRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Federated: cognito-identity.amazonaws.com
            Action: sts:AssumeRoleWithWebIdentity
            Condition:
              StringEquals:
                cognito-identity.amazonaws.com:aud: !Ref IdentityPool
              ForAnyValue:StringLike:
                cognito-identity.amazonaws.com:amr: authenticated
      Policies:
        - PolicyName: OwnProfilePictureOnly
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:PutObject
                  - s3:DeleteObject
                Resource: !Sub "${ProfilePictureBucket.Arn}/profile-pictures/${!cognito-identity.amazonaws.com:sub}/*"

  IdentityPoolRoles:
    Type: AWS::Cognito::IdentityPoolRoleAttachment
    Properties:
      IdentityPoolId: !Ref IdentityPool
      Roles:
        authenticated: !GetAtt AuthenticatedUserRole.Arn

Outputs:
  UserPoolId:
    Value: !Ref UserPool
  UserPoolClientId:
    Value: !Ref UserPoolClient
  IdentityPoolId:
    Value: !Ref IdentityPool
  ProfilePictureBucketName:
    Value: !Ref ProfilePictureBucket
  Region:
    Value: !Ref AWS::Region
```

With that, I now have an infrastructure for login and register. This is helpful because if I needed to recreate this same infrastructure in different environments, such as production, development, testing, etc, I now have a way to replicate it in a simple way saving time and headeachs in the long run. 

This was an interesting research that I enjoyed doing and hopefully, with more time, will spend even more time and will use it in future projects. 

# Resources Used

- [What is Infrastructure as Code?](https://www.youtube.com/watch?v=zWw2wuiKd5o)
- [AWS Cloudformation Step by Step Tutorial - Create a DynamoDB Table!](https://www.youtube.com/watch?v=YXVCdGyHDSk)
- [Create and Delete an AWS CloudFormation Stack | Step-by-Step Tutorial for Beginners](https://www.youtube.com/watch?v=fmDG-W5TFp4)
- [AWS resource and property types reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html)
- [CloudFormation template format](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-formats.html)
- [CloudFormation template sections](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/template-anatomy.html)