# Rekognition

### Diagram

![Rekognition](https://user-images.githubusercontent.com/2099381/190881019-b0a6d4b9-8907-459c-add5-1a25acb309f1.svg)

### Create function to process images

```bash
code ./services/functions/process.ts
```

```ts
import {
  S3ObjectCreatedNotificationEvent,
  S3ObjectCreatedNotificationEventDetail,
  SQSHandler,
} from "aws-lambda";
import { AWSError, Rekognition, S3 } from "aws-sdk";

const rekognition = new Rekognition();

const s3 = new S3();

const getLabels = async ({
  bucket,
  object,
}: S3ObjectCreatedNotificationEventDetail) => {
  const labels = await rekognition
    .detectLabels({
      Image: {
        S3Object: {
          Bucket: bucket.name,
          Name: object.key,
        },
      },
    })
    .promise();
  console.log("Image has been processed", object.key);
  return labels;
};

const deleteImage = async ({
  bucket,
  object,
}: S3ObjectCreatedNotificationEventDetail) => {
  try {
    await s3
      .deleteObject({
        Bucket: bucket.name,
        Key: object.key,
      })
      .promise();
    console.log("Image has been deleted");
  } catch (error) {
    console.log(error);
  }
};

export const handler: SQSHandler = async (sqsEvent) => {
  sqsEvent.Records.forEach(async (record) => {
    const { detail }: S3ObjectCreatedNotificationEvent = JSON.parse(
      record.body
    );
    const { key } = detail.object;
    try {
      const labels = await getLabels(detail);
      console.log(labels);
    } catch (error) {
      const awsError = error as AWSError;
      console.log(awsError);
    } finally {
      await deleteImage(detail);
    }
  });
};
```

### Deploy infrastructure

The first start should take several minutes as many AWS resources need to be created (it has taken 10 minutes for me). Make sure to insert the correct AWS profile name according to your `~/.aws/credentials` file.

```bash
npm start
```

### Test on SST Console

```
open https://console.sst.dev/sst-rekognition/YOUR_AWS_PROFILE/local
```

<table>
  <tr>
    <td>
<img width="640" alt="image" src="https://user-images.githubusercontent.com/2099381/189547173-fb97caa8-2153-4bb7-a329-b6519aa6d93f.png">
</td>
    <td>
<img width="640" alt="image" src="https://user-images.githubusercontent.com/2099381/189547182-f77a15b4-8b79-46bd-b048-9bc1cd4d6a24.png">
</td>
  </tr>
<table>

### Commit

```bash
git add .
git commit -m "Rekognition"
```

### Next step

[DynamoDB](04-DynamoDB)