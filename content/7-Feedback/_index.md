---
title: "Sharing and Feedback"
date: 2026-12-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Reflections on my internship

I am **satisfied** with my internship at First Cloud AI Journey. Our workshop gave me a chance to move an image processing model from my laptop to AWS and follow what happens between an image upload and the moment the results appear on the map.

#### 1. Learning and working environment

The office was spacious and well ventilated. The chairs were comfortable, and the desks had room for both my laptop and my notebook. I especially appreciated having a power outlet within reach during long lab sessions.

#### 2. Support from the admin team

The admins were always ready to answer my questions. One clarification about the Portal was particularly helpful. Since my report already included the event write-ups and photos, I could leave the Event Proof section of the submission form blank.

#### 3. Applying what I learned at university

When studying image processing, I usually focused on how accurately a model could outline a burn scar. Building the application made me think about what happens when someone uploads a valid `.tif` file with only 3 bands and the model needs 12. At that point, the user needs to know what kind of image to choose instead.

#### 4. Explaining test results

While writing about ONNX on Lambda, I came across two timings for the same run. Image processing took 31.61 seconds, while Lambda reported 32.39 seconds for the entire invocation. Since then, I have taken care to explain what each measurement covers so that readers can compare it with their own results.

#### 5. Working together

One test stood out because the image processed successfully but no alert email arrived. Using the AWS Console screenshots Tưởng sent me, I matched the result on S3 to the DynamoDB record by job ID. The estimated area was 7.34 hectares, below the 10-hectare alert threshold. When we tested several images in a row, sharing the job ID helped us make sure we were looking at the same run.

#### 6. Learning from the community

I appreciated being able to attend community events at the office. During the 90-minute challenge with Kiro, the hardest part for me was describing exactly what the application needed to do. Other participants showed me how to break a request into smaller parts that were easier to test.

---

### Overall satisfaction and feedback

**What did you find most satisfying about the internship?**

I became more confident learning a new AWS service on my own. I got into the habit of reading the documentation and trying a small example before applying it to our project.

**What could the program improve for future interns?**

I would like each team to have a chance to briefly share a problem they encountered during their workshop. I would be particularly interested in what they checked first and which clues led them to the cause.

**Would you recommend FCAJ to your friends? Why?**

Yes. I would recommend it to friends who have built a project on their own computer and want to deploy it on AWS. The labs let them try each service individually before combining them in a project.

---

### Suggestions and plans after the internship

**Testing the workshop instructions**

I suggest that teams exchange guides and try one short task, such as uploading a sample image and finding the result on the map. A quick note about where the reader had to stop and ask a question would help the authors see which steps need a clearer explanation.

**What I plan to learn next**

I want to keep studying AWS on my own and try using AWS SAM to automate part of our deployment. I plan to start with the Lambda function that serves the API, then practice recreating and cleaning up the associated resources using a single template.

Thank you to the admins and my fellow interns for sharing their experiences throughout the internship. I especially appreciate the time Tưởng spent with me checking each test case and finishing our documentation.
