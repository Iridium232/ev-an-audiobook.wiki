#Welcome to the everything-an-audiobook wiki!

This app was created by Joshua Reynolds. It was his final project for Dr. Zappala's CS360 class at BYU.

It is hosted at: ec2-54-84-216-105.compute-1.amazonaws.com:3000​

##Description:



This app provides a much needed ad-free text to speech service. It is useful and handy for auditory learners (like the author) who retain information much better by hearing it spoken aloud. Unfortunately, nobody has time to read aloud to them as they sit leisurely back in a hammock. It also helps people on the go who can absorb information while commuting, traveling or even shoveling snow. It can save lots of time. It allows users to store texts and come back to them later. All you need is an internet connection!

###Home Page

[[images/Home.png]]

The app must start with a login page so that users can see their stored texts and retrieve them right away. The home page is simple and has a short description of what is on there

###Reader

[[images/Reader.png]]

Once logged in, users can access the Reader page. The reader page has some instructions on top as well as a count of the number of stored texts this user has. There is a box below that can be filled with text. When the Save button is pressed, the user can name the text and archive it for later. Archived texts are stored below the reader in a list and can be retrieved with a double click. When the Read button is pressed, a request is made to the VozMe service which will open another window to play the sound of the text being read. 

### About page

[[images/About.png]]

The app also has an About page that is a much-condensed version of this wiki. It gives a little description of the site and why I made it. It aslo directs attention to the license published by the text-to-speech service, Vozme, that they require to be displayed whenever their service is used on another site. That is their conditions for using their free service.


##Database Schemas

There are two types of objects in the database. One is the User object. The other is the SavedText object.

###The User Object

This object stores users along with their name, username, and password (hashed and salted for security). It is used to authenticate users.

    var userSchema = new Schema({
      name: String,
      username: {type: String, index: true, unique: true},
      password_hash: String,
    });



###The SavedText Object

This object stores text items according to their user and the name the user gave these texts. Each one is associated with one and only one user. The "title" is the name the user gave to save the text. "text" is the text saved to be read later. "created","due", and "completed" are not used at all. They are merely relics of my adaptation of the List-o-Matic example code.

    var textSchema = new Schema({
      user: {type: ObjectId, ref: 'users'},
      title: String,
      text: String,
      created: {type: Date, default: Date.now},
      due: {type: Date, default: Date.now},
      completed: Boolean,
    });

##Future Work

This app has all the basic funtionality it needs to be useful. But there are ways it could be improved:   
- First, it could be improved by allowing users to bookmark where they were and pick up listening in the middle of a chapter.  
- Second, it could have the option of different voices (male/female, etc)  
- Third, it could overcome the ~10,000 word max by either using a different text to speech engine or by stringing multiple sound files together. It would also be good to keep users from accidentally creating multiple text-to-speech windows at a time because they talk on top of each other.   
- Fourth, it would be nice to have a way to recover passwords - preferably through email.
- Fifth, the home page must be improved to better explain the features of the site and attract attention to it. Users will be far more likely to register when they know what they are getting from this awesome app.
