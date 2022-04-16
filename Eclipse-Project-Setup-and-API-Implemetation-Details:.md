Go to App Engine in the ecllipse. Click on Create New Project

Go to Google App Engine Standard Java Project Add your Project name.:

![163526513-966c943f-a508-41e6-9e21-a4ec80010c3e](https://user-images.githubusercontent.com/100237246/163684676-7149a581-abc1-4cc7-9323-fabcf4c09c4e.png)

Check Create as Maven Project.

![163526876-ca5b15a1-6297-4ac6-97b1-000f0e27c59b](https://user-images.githubusercontent.com/100237246/163684702-18946046-7622-4118-87f9-3a583eec6716.png)

Add The Dependnceies:

![163527009-96f839f8-bce9-4232-b03a-42be562f39a4](https://user-images.githubusercontent.com/100237246/163684721-f19b286a-45f9-40d0-af59-13b8a9adf5b1.png)

Uploading the files to google cloud storage:

![WhatsApp Image 2022-04-15 at 4 44 20 AM (2)](https://user-images.githubusercontent.com/100237246/163684743-92b6318d-237e-444b-8563-8e8326a7a34c.jpeg)

NEXT STEPS:

Add the required dependencies in pom.xml file.

Here In the google-cloud-vision - artifact is necessary for detecting labels.

Next step : 

is to create application jsp pages and create their corresponding servlets. index.jsp: Page to upload image to the application. The Upload.java servlet gets the requests.

index.jsp - Allows us to upload an image.

Upload.java - It is a servlet that gets the request. After receiving the request, the image is converted to blobbytes. BLOB allows us to manage the creation and serving of large, immutable blobs to users. After that it is processed in the method getImageLabels() in order to to fetch the image labels by using the Google CV api. The fetched label results are then redirected to the view using labels.jsp