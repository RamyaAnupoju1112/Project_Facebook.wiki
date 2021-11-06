Welcome to the ExerciseFB wiki!


It's a fun app Many times we are curious about what atmosphere suits best with the existing picture, with this Application we can suggest the atmospheric picture with respect to the user uploaded photos or photos from Facebook. The uploaded photo is stored in google cloud storage and then by using the Cloud Vision API we can Detect image properties.

Fun App: [https://exsaas-312423.appspot.com/](https://exsaas-312423.appspot.com/)

## Group : 
Group 3
## Members:
Aravind vytla,Ramya Anupoju,Omkar Mandava,Manish Kakarla
## Course:
CS651 | Web systems
## Status :
 Our application is working with no bugs

### Table of contents:
1. Description
2. Demonstration of Application working
3. GAE issues and GAE Datastore
4. JAVA code Documentation
5. Code
6. Youtube
7. Analytics Report

# 1. Description:
## 1.1 Code repository
[Github Code Repository:](https://github.com/manishkakarla/ExerciseFB)
## 1.2 Project Proposal:
[Project Proposal](https://github.com/manishkakarla/ExerciseFB/wiki/projectproposal)
## 1.3 GitHub Commit History
![image](https://user-images.githubusercontent.com/43845694/116979409-d33de000-ac79-11eb-8fdf-5cc457361649.png)
![image](https://user-images.githubusercontent.com/43845694/116979619-139d5e00-ac7a-11eb-83f5-dc113b0882d2.png)


## 1.4 java Class:-
1.4.1 DetectProperties.Java - This class performs the following task: 
    1) Invokes Cloud vision API and fetch the Dominant Colors for the images retrieved from Facebook.
    2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

1.4.2 Upload.Java - This class performs the following task:
    1) Invokes Cloud vision API and fetch the labels for the images uploaded to blobstore from Desktop.
    2) Store and retrieve image_ID, image_URL, and the labels to/from the Datastore.

## JSP Files:-
1.5.1 Home.JSP -
1. Provides an interface to select images either from Facebook or upload from the local file system.
2. If the user selects an image from Facebook, then pass the selected image will be sent to the 
    servlet for processing.                                                  
3. Upload the file from the local file system to the blobstore and invoke the "Upload" servlet 
    for processing. 

1.5.2 Labels.JSP - share an image to Facebook account -
1.  Display the response from the servlet containing the image and the corresponding Dominant Colors from CloudVision.

2. Provide an option to share the image along with the labels converted as hashtags to Facebook.

# 2. Demonstration of Application working:
## 2.1 Home Page of the Application:

![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20203623.png)
## 2.2 Choose an Image from Facebook:
``2.2.1 Click on "Choose from Facebook" and then the user can log in to their Facebook account``
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20203925.png)

``2.2.2 After log in to Facebook, User can see their name "Continue as 'Your Username'" ``
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20203925.png)
``2.2.3 Click on the "Continue as 'Your Username'" button, it will redirect to the next page. In that page, 
user can see all the images they are having in their account. Also, the user can choose an image to 
merge similar Dominant color image . Also, the user currently has 3 images. The same will be displayed on the  Application when I click 
"countinue as 'user name'"``
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20205239.png)
``2.2.4 User can select any photo for processing the labels ``
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%20(285).png)
``2.2.5 After choosing the image when the user clicks on the image, the image will be sent to 
Google Cloud vision API to generate Dominant colors along with scores. Whichever color return a score of more than 
75% will be sent to Google Datastore along with ImageID and ImageUrl.``
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/gcdse)
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/gcdsep)``

``2.2.7 Retrieve the same information from the datastore and display it on the browser. ``
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20211220.png)
## 2.3 Upload an Image from Desktop:

2.3.1 Here, Users can choose either from Desktop or from Facebook. In this example, I chose an image 
"images" from desktop
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20211854.png)
2.3.2 Google Cloud vision API process the image and Detect Properties to get dominant colors, and colors that have got more than 
75% will be sent to Google Datastore with image_id and image_url
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20211749.png)

![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/gcdse)
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/gcdsep)
### 3. GAE issues and GAE Datastore:
## Part 1: Any special issues or modifications made

We only had one issue, which was uploading the returned API objects for the Dominant Colors. To alleviate this issue, we constructed the the returned API data as a formatted Json string and stored it as a string. Then we retrieve back from the data store we parsed it so we can use it to construct the API call.
Here are the snapshots of all the entities in the GAE dashboard and datastore:
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20215117.png)
## Part 2: Discussion on what data is stored and retrieved using GAE datastore
Properties:
Name/ID-this is the Key that datastore creates to identify each entities.
colors - This holds a JSON String that contains the dominant color data we get back from the Google Vision API. The data property in JSON is an array of Object that holds the values of RGB and the score/percentage of that color in the picture.
fb_image_id - this is the id for the current photo.
image_url - this is a URL of the image source.
user_id - this is the facebook id of who owns this photo.
# 3.1 Google App Engine:
Screenshot showing app usage on the google app engine:
![](https://github.com/manishkakarla/ExerciseFB/blob/master/images/Screenshot%202021-05-03%20215618.png)
# 4.Java Code Documentation
URL for the index page of the javadoc
http://csweb01.csueastbay.edu/~dr3929/doc/index.html
# 5.Code:
[Github Code repository path:](https://github.com/manishkakarla/ExerciseFB)
# 6.Youtube:
[Youtube demonstration](https://youtu.be/heBNuxlbn1g)
# 7.Analytics Report
[Report](https://drive.google.com/file/d/1q9TmK2TTLyFI_ABuSetZCfYU6ibUY960/view?usp=sharing)

