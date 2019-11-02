This section will host the notes from our SCRUM meetings that will look cleaned up and more readable to a user wanting to know the progression of our project. The notes will be included in the final project report at the end for our Book and Document Distribution Tool (BDDT). Joseph has also provided a lucid chart diagram that explains how BDDT should operate before adding in our code.


<h1>September 3, 2019</h1>

Our team has come to agreement on what project we would like to develop. Joseph has introduced an idea of taking certain kinds of documents that can be parsed out and displayed on a neat format. The use of this tool is to help users who live in rural or areas with poor Internet reception. The user will be able to upload their document, and the code should be able to parse out all the text and remove any images of the files. Then the parsed document will be stored in our database that will be available for the public to view in the directory. 

<h3>Front end implementation</h3>
At this time, our front end developers will be working in HTML/CSS with the possibility of moving into Angular.

<h3>Back end implementation</h3>
At the time of this writing, we will be looking at using Python and/or Tesseract to handle the parsing script.

<h3>Implementation Questions</h3>

Once we agreed with Joseph's idea, we had a multiple amount of questions to figure out as we started or analysis phase.

The first question we came to was what will we use as a sort of database? We have an advantage that all we are storing are documents, which will not require a large amount of storage for hosting. One solution we proposed was to keep the documents stored on a raspberry pi server.

Our next question came to be how long did we want this website to be available for? Do we want this website to exist after the current semester? This would be a great example to keep on our resumes.

The most difficult question we figured would be how would we call the computation? Joseph has knowledge on using AWS Lambda function. If we decide to implement AWS Lambda and it can call the parsing script successfully, we would not have to worry about the function going down for maintenance.

We now asked about where would we like to host our website? One suggestion made by Hans was using GitHub gh-pages using Jekyll. Another was hosting the website on Amazon's S3 buckets. Since the website is for education purposes, we may acquire a student account where we would not have to put up any financial costs.  

<h1>September 6, 2019</h1>
Because our website will be lightweight, the end goal on the front end will be having a basic layout. The basic layout may take for of WordPress, but with out own custom css. Jace and Kaitlyn will have the challenge of creating a css style that is easy to implement but not appearing like a website from the early 90's. Because of this, we may be avoiding using images or icons that can cause the site to load slowly on poor Internet connections.


With constant uploads, we will want a page that can serve as a directory. The page in the directory could possibly list our most recent PDFs that have been uploaded. These uploads can also have sections or tags based on education, manual, literature, or any kind of genre we believe will be added in. 


The team has also been discussing at length about having two different versions of our site. Obviously, we ant one that has just the basics for our consumers to use on poor internet connections. The other, more dynamic version of the site, we could make available with a link at the top of the page for users wanting a more aesthetically pleasing experience. 


One last note regarding how we want to present our PowerPoint. We have it summarized as the following: Summary, How BDDT Works, Front End, Back End, Documentation, Roadblocks, and FAQ. This should cover everything we need for the presentation since we are still in the concept phase. Each team will be using their preferred development environment but  have their branches assigned to the GitHub page.  

<h1>September 16, 2019</h1>
We're now focusing on how we want our user stories to develop and reflect our code design. We have a list of a general audience this will be targeted to. The list is as follows:

- Educators
- Students
- Professionals in a poor internet field

This list will build as we gradually develop our code design. 

As we start to analyze what we would like to start incorporating into the backend, we still need to develop how to read the PDF. We considered using Tesseract OCR to be able to read and scan PDFs to. Our architecture issue may been string or depending on a common/global variables. This may result in a "hand off" or fetch location when pressing the upload button. 

Another problem concerning the team is the code could save the original file uploaded and not output correctly. This also corresponds into a storage problem. The solution we have been looking at is using the AWS Lambda function to take care of this. 

<h1>September 18, 2019</h1>
Our code is going to reflect as clear on our user stories as possible. Once we started going through and making a DFD lucid chart of what we suspect the code implementation should be, we found a better idea and clarity regarding our backed implementation. This also brought up the question of will we allow different file formats to be uploaded. For example, are we only going to allow .docx files to be uploaded or can we handle multiple file extensions? This will be down the line, along with the question of do we need to establish SFTP or a protocol on file transfers?

For file uploading, do we need to have just an upload button or can we allow a user space to drag and drop the file in? In this case of drag and drop, is anything else needed for the implementation?

<h1>September 30, 2019</h1>

Now the team is coming to the question of finding a balance. Although the website is suppossed to look as simplistic as possible, at least for users on rural or poor connections, we still want to add some style. 

<h1>October 2, 2019</h1>

Hans has added the additional tasks to trello. This includes everything for documentation, front-end, and back-end. The beginning tasks have been added to start, with more coming through as the project progresses. 

Kaitlyn has also begun work on the directory page. She has a mock representation of what we would like the directory to appear as. This may change over time, but it will help her get started on the design. 

Jace currently has his first draft of the upload page on his github branch. The tema will look over the design and give our input on what's good and what can be changed. 

Al from our knowledge has the parsing method figured out. Now we would just have to understand what we would like for formatting. This will go along with the stylesheet we want for the website.

<h1>October 10, 2019</h1>

We have learned today that our first demo that is suppossed to be for the class will be due in about two weeks. From what we gather, we assume that we just have to demop how far we have progressed. This may include front-end, back-end, and doucmentation purposes. 

For the first part of the demo, we should have the home page and possibly the upload page. Hans has also asked to add a small documentation section on the website to help us with anyone wanting information about the website. 

Jospeh is still in the process of figuring out how to trigger the lambda functions. We have some outside resources that may be able to point us in the right direction. Jospeh and Hans will be discussing this later today.

Our next primary questions is for directory and filtering out results is how will we approach this? We also may have the consequence of handling copyright information. This may include having a moderator approve documents being uploaded.

<h1>October 14, 2019</h1>

A demo of our site is currently being hosted on Amazon's S3 bucket for testing. This is only for the home page and upload page. Currently, the upload page is only ecstatic, though we have the parser that will be behind the button ready to go.

We learned that Jace had to use html/css for the styling of the page versus trying to use Angular. Using the code in angular was causing more problems than what it was worth. In this case, it would just be easier to use html/css.

The parsing script that was developed by Al using Python is complete. Al demonstrated to us how it works by taking the first chapter from our textbook for Software Development. The next step for this will be having the parsing script take in different file formats. 

We have found a possible problem if we include javascript with the S3 bucket container. Depending on how the labda works, this may conflict with us trying to run any other scripts on our website. This might also lead us to having to host our site on a pi server instead of S3 bucket. Research on this is still in progress. 


<h1>October 16, 2019</h1>

We acknowledged that we are confident that our first demo coming up next Friday should be a success. What we have working is the following;

- Jace's home page works and we have the file upload page
- Al's parser is working correctly off of his machine.
- Beginning the design on the directory page.

In short, we have a beginning and end and now we are coming to the process. In the middle, we are still dreaming of how the link the directory to everything on the site. 

The parser that Al has developed stores the html , generates an html file, and what will be sent back is an html file to the user. What we have found is that different file formats will have a different default parse. The formatting, for the time being, is not ideal but is at least consistent. In the next phase, we will see how to parse can center the text and choose a legible font. 

As a stylist choice, we may also add a border around the page. This can help with user eye strain and we can keep their attention focused on the information.



<h1>October 18, 2019</h1>

A rather short meeting regarding everybody in the group today. From this point, we will begin trying to merge our back end code with the front end as well.

Our first test is to get Jace's index file to work with Al's parser. When a user clicks the button to upload the document, we should be able to have the output of our desired format.

Joseph on his end will begin working on the labda side to put Al's parser in so that it runs each time its operated on a different user. 

Katelyn is designing the directory and will possibly be ready for the second demo. Questions for her side will come up after our presentation.

Hans will begin the heavier portion of documentation. This includes putting everything together for the wiki and report, transcribing the notes into readability for all users, and documenting both the front and back end code. 

<h1>October 30, 2019</h1>

After our first meeting regarding our demo, we now have possibly our first roadblock that we may be running into with the database. there are also questions that we must think about how we want to approach finishing the front end side.

The homepage will probably go thorugh its first revision once we have some time to dedicate on the front end side of things. We will add some elements to the homepage that can be more aquatinted with mobile users. We may put in place the hamburger option that will let the user go back to directory, uploads, and documentation section of the site.

Another question we have asked is can we make SQL compatible with Amazon's S3 bucket? Al and Hans both agree that there has to be some research or documentation on how to implement with an SQL database correctly. It just seems to prepostorus to not have been done before. This also lead us to the question of do we want to keep an SQL database at all or use a different method?

For users wanting a secure access or keeping the doucment private, Al raised a point of how would we keep track of the users who would want to see the pdf? Users technically are there based on the shared link. We don't want to have users in the sense of having accounts and logins/passwords> instead, the link would take the users into the pdf that will not show up in the database. Otherwise, we would have to keep the docuemtns available to all who visit the site. This also raises the quesiton of do we want to offer a private or secure document setting? We still may add characters on the link, but may expand it to twelve characters with mixed characters. This at least gives the users a sense of security withouth going through the hassle of creating login and registering for the website.

For searching the directory, how do we want to limit the scope of the user? We had thought about giving them a multitude of options when it came to searching the direcotry. We now may only give them a search based on document only. We could give them a textox to enter the name of the document. The only drawback is if we use and SQL database, they may have to enter the name of the document exactly as it should be. SO in other words, one accidental misspell could have them not locating the document.

With the users being whoever knows the unique link, we leave the option for the users to police themselves on who knows and has access to the link instead of keeping it up on our end. For the time being, this can be used as our default option unless we have time to do something different. 


 