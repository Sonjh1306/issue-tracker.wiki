- GitHub Actions와 AWS CodeDeploy를 이용해서 배포 자동화 진행

### GitHub Actions Script
#### deploy.yml
```yml
name: Deploy Spring boot to Amazon EC2

env:
  APPLICATION_NAME: issue-tracker
  S3_BUCKET_NAME: shion-deploy
  PROJECT_NAME: issue-tracker

on:
  push:
    branches: [ deploy ]
  pull_request:
    branches: [ deploy ]
    
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-18.04
    steps:
      - uses: actions/checkout@v2

      - name: Set up JDK 11
        uses: actions/setup-java@v1
        with:
          java-version: 11

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew
        shell: bash
        working-directory: ./BE/issue_tracker/
      
      - name: Build with Gradle
        run: ./gradlew bootjar -x test
        shell: bash
        working-directory: ./BE/issue_tracker/
        
      - name: Make zip file
        run: zip -qq -r ./$GITHUB_SHA.zip .
        shell: bash   
        working-directory: ./BE/issue_tracker
        
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{secrets.AWS_ACCESS_KEY_ID}}
          aws-secret-access-key: ${{secrets.AWS_SECRET_ACCESS_KEY}} 
          aws-region: ap-northeast-2

      - name: Upload to S3
        run: aws s3 cp --region ap-northeast-2 ./BE/issue_tracker/$GITHUB_SHA.zip s3://shion-deploy/$PROJECT_NAME/$GITHUB_SHA.zip
        
      - name: Code Deploy
        run: aws deploy create-deployment --application-name $APPLICATION_NAME --deployment-config-name CodeDeployDefault.OneAtATime --deployment-group-name dev --s3-location bucket=$S3_BUCKET_NAME,bundleType=zip,key=$PROJECT_NAME/$GITHUB_SHA.zip
```

#### appspec.yml
```yml
version: 0.0
os: linux

files:
  - source: /
    destination: /home/ubuntu/issue-tracker

permissions:
  - object: /home/ubuntu/issue-tracker
    owner: ubuntu
    group: ubuntu
    mode: 755
hooks:
  AfterInstall:
    - location: deploy.sh
      timeout: 180
      runas: root
```
### 배포스크립트
#### deploy.sh
```sh
#!/usr/bin/env bash

REPOSITORY=/home/ubuntu/issue-tracker
cd $REPOSITORY
JAR_NAME=$(ls $REPOSITORY/build/libs | grep '.jar' | tail -n 1)
JAR_PATH=$REPOSITORY/build/libs/$JAR_NAME
fuser -k 8080/tcp
nohup java -jar $JAR_PATH >> /home/ubuntu/deploy.log 2>&1 &
```