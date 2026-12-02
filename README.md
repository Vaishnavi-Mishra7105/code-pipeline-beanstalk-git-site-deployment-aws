# PHP Application Deployment Using AWS CodePipeline and Elastic Beanstalk

 Project Overview

This project demonstrates the deployment of a PHP web application using AWS CodePipeline and AWS Elastic Beanstalk.

The main objective of this project is to implement a CI/CD pipeline that deploys application code to a testing environment first. After testing, the deployment moves to the final environment only after manual approval.

I created two Elastic Beanstalk environments for this project:

- php-dep: Testing environment
- php-dep-final: Final deployment environment

This approach helps ensure that application changes are tested before being released to the final environment.

 AWS Services Used

- AWS CodePipeline: To automate the application deployment process.
- AWS Elastic Beanstalk: To host and deploy the PHP application.
- GitHub: To store and manage application source code.
- GitHub App Connection: To connect GitHub with AWS CodePipeline.
- Manual Approval: To control the final deployment process.

 Project Architecture

The deployment process follows this workflow:

GitHub → AWS CodePipeline → Testing Environment → Manual Approval → Final Environment

 Pipeline Stages

 1. Source – GitHub

The source stage connects to my GitHub repository using a GitHub App connection and fetches the latest application code.

 2. Deploy – Testing Environment

The application is deployed to the AWS Elastic Beanstalk environment named php-dep.

This environment is used for testing and verifying application changes before the final deployment.

 3. Manual Approval

After successful deployment to the testing environment, the pipeline waits for manual approval.

I can review the application in the testing environment before approving the next stage.

 4. Final Deployment

After manual approval, AWS CodePipeline deploys the approved application to the second Elastic Beanstalk environment named php-dep-final.

This is my final deployment environment.

 Deployment Workflow

1. Push application code to the GitHub repository.
2. AWS CodePipeline fetches the latest source code.
3. The application is deployed to the testing environment (php-dep).
4. Verify that the application is working correctly.
5. Approve the manual approval stage.
6. The application is deployed to the final environment (php-dep-final).
7. Verify the final deployment.

 Screenshots

I have included screenshots of the project to demonstrate the configuration and successful deployment process.

 1. Elastic Beanstalk Website
Shows the PHP application hosted using AWS Elastic Beanstalk.

![Elastic Beanstalk Website](screenshot/beanstalk-site.png)

 2. CodePipeline GitHub Connection
Shows the GitHub connection configured with AWS CodePipeline.

![GitHub Connection](screenshot/code-pipeline-connection.png)

 3. CodePipeline Stages
Shows all four pipeline stages and their successful execution.

![CodePipeline Stages](screenshot/code-pipeline-stages.png)

 4. Default Website
Shows the default website before application content changes.

![Default Website](screenshot/default-site.png)

 5. Final Deployment
Shows the application running on the final deployment environment.

![Final Deployment](screenshot/deployment-public-server.png)

 6. Manual Approval
Shows the manual approval stage in AWS CodePipeline.

![Manual Approval](screenshot/manual-approval.png)

 7. Testing Environment Content Update
Shows the updated application content in the testing environment.

![Testing Environment](screenshot/update-content-testing.png)

 Project Outcome

Successfully implemented a CI/CD pipeline using AWS CodePipeline, GitHub, and Elastic Beanstalk.

The application is first deployed to a testing environment. After manual verification and approval, the same approved application is deployed to the final environment.

All four stages of the pipeline executed successfully.

 Skills Demonstrated

- AWS CodePipeline configuration
- GitHub integration with AWS
- AWS Elastic Beanstalk deployment
- PHP application hosting
- CI/CD pipeline implementation
- Multiple environment management
- Manual approval and controlled deployment
- Application deployment verification

 Conclusion

Through this project, I gained practical experience in implementing a CI/CD pipeline using AWS services.

I learned how to connect GitHub with AWS CodePipeline, deploy a PHP application to Elastic Beanstalk, use separate testing and final environments, and implement manual approval before final deployment.

This project helped me understand how application deployment can be automated and controlled using AWS DevOps services.