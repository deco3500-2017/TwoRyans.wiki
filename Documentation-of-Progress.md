
***
# ZORE

## Innovation Showcase
Overall the innovation showcase was a resounding success. It was great to get some feedback from other designers about directions we could take ZORE in the future and how we might go about furthering our user-centered design process. Attendees seemed impressed with the overall concept and weren't surprised that our user-testing with students had yielded mostly positive results. The overwhelming consensus for the direction of future research was that it should be focused on ensuring the product could easily be used by teachers. Despite this some encouraging feedback was also provided about our project being very appropriate for the problem space (interactive learning in the classroom). Positive feedback was particularly offered for keeping the design of the prototype as broad as possible so that it could be applied to multiple areas of the school syllabus.

**Feedback From Innovation Showcase**
- Add in feature to provide longterm feedback/statistics to teachers.
- Investigate more appropriate colour schemes for target audience.
- Conduct more user testing (with teachers).
- Improved UI for package creation (potentially with the ability to import/export info through an excel spreadsheet or similar).
- Category labels that rotate or display in multiple orientations.
- Cards that become transparent over category labels or center button.

## Standup 3 Agenda
**Ryan P:**
- Implemented save/load feature on the prototype.
- Attempted to test on the multitouch screen.
- Started adding touch events.
- Started adding multimedia cards for game.

**Ryan dW:**
- Compiled data of teacher surveys (trends, similarities & differences between teachers and their experiences etc)
- Scheduled a meeting with a teacher to test the digital prototype via laptop (18/10)
- Contacted potential users and arranged a testing date (22/10)
- Troubleshooting issues with touchscreen 
- Updated process wiki (ported from Dropbox -> Github)

**Annie:**
- researched designing for children
- compiled new colour schemes and fonts
- rehauled gui + skins of buttons, interactables in unity

## The Process So Far
### Paper Prototype

08/09/17:   
On the week commencing 04/09/17 (Workshop on 05/09), we designed and constructed our paper prototype. We designed two games for our users to test, and will observe the outcomes. The first activity is a grammar-based game that involves categorising 'random' words into four groups (adjectives, nouns, verbs, and pronouns). Users are to be instructed to flip over cards and designate the correct section in which to place the cards. A 'button' situated in the middle of the table is intended to be used upon completion of the task. The second game we created was within the mathematics domain, and requires students to 

See the two below images of the paper prototype:

![Paper Prototype Img1](https://puu.sh/xZdKA/cf59e41865.JPG)    
![Paper Prototype Img2](https://puu.sh/xZe9d/ca0eafc5fa.JPG)

### User Testing (Paper Prototype)

11/09/17:     
On Sunday the 10th of September, we visited a Sunday School in Acacia Ridge to conduct our first round of user testing using our paper prototype. We obtained consent from the parents of four children ranging in ages from six to eleven, and after (very) briefly instructing them on how to use the 'table', we observed their behaviours and interactions. See below the photos and videos that captured the general process:

![User Testing Img1](https://puu.sh/xZeFs/d820adf7ae.JPG)
![User Testing Img2](https://puu.sh/xZeG0/297328f3b2.JPG)
![User Testing Img3](https://puu.sh/xZeGz/ce830d5771.JPG)

These were the shorthand notes that were taken during the process, which have since been turned into more meaningful comments to assist us in the development process:    

**> Maths game:**    
> One girl is hanging back     
> They don't seem to understand it's the sum to number    
> Eventually caught on      
> Find it easy enough    
> Enjoy working as a group    
> Wish there were more people     
> Prefer picking up cards as opposed to virtual flipping    
> Too easy to learn anything     
> "All of us were winners!"    

**> Grammar game:**      
> They seem confused about grammar     
> Not really working together     
> Seemed more to confirm predetermined answers rather than talk    
> Seemed to palm off problem cards to each other     
> Somewhat copying each other     

**> General comments:**        
> Quite tricky for three of the four users (grammar game)     
> Grade 5 - seemed to be just right (age group)    
> Liked competition    
> Liked first game more - liked working as a collective team    
> Would enjoy more people on team    
> One team discussed, other team delegated    
> Face up: liked being able to see the words     
> Cards unsure: one person still decides    
> Screen was squashed for space    

Lastly, since our target users are under the age of 18, it was paramount that we obtained consent from the guardians of the children, which can be found at the following link:     
[Consent Forms Paper Prototype Testing](https://drive.google.com/open?id=0BzpCenDzhk7VY2UySTF5Q21Zb3M)

### Teacher Surveys

05/10/17:      
Throughout the weeks commencing 26/09 and 03/10, we conducted teacher surveys. We got in touch with four teachers, with experience ranging from 1 year to over 25 years, to find out how best to integrate our software with their learning environments. The survey questions were as follow: 

_How long have you been teaching for?_          
_Do you teach the same class for a whole day, or a specific subject (please specify if a specific subject)?_         
_How much time would expect to spend preparing an average lesson plan? _         
_Describe your current process for drafting a lesson plan?_         
_How familiar are you with interactive technologies?_         
_Which concept(s) are the least engaging for students in your opinion (please name at least one)? _         
_Which concept(s) are the most difficult for students to understand in your opinion (please name at least one)? _     
_Which concept(s) are the most engaging for students in your opinion (please name at least one)? _         
_What are some challenges you face when trying to facilitate group work in your classroom? _         
_What topics do you normally structure group learning activities around?_         
_Give one example of a group activity. _         
_What do you think are the benefits of group learning activities? _          
_What do you think are the pitfalls of group learning activities? _
 
Of the four teachers surveyed, one politely declined to have their audio recorded, but we have a full transcription available at the Google Drive link below. The rest of the audio files can be found at this link:       
[Teacher Survey Audio Files](https://drive.google.com/open?id=0BzpCenDzhk7VRmhza000bFI1UTA)

### Building the Software (Paper -> Digital Prototype)  
09/10/17:          
During the week commencing 09/10, we started testing using the interactive table's screen with mixed results - while the program ran smoothly and as expected, we were unable to properly get the touchscreen aspect to engage, and will investigate this on 17/10.     
[Digital Prototype Demo (No Touchscreen)](https://drive.google.com/open?id=0BzpCenDzhk7VMWRxOGE2cmpkNU0)

### Update post-touchscreen issue
17/10/17: 
After having initially had some trouble engaging the touchscreen properly, the issue was resolved. After the appropriate drivers were installed and a full reboot was done, the screen was working as expected and we were able to start doing some testing of our own. 

### User Testing (Digital Prototype)
22/10/17:      
On 22/10/17, we commenced Digital Prototype User Testing.       
Due to unforeseen circumstances that were only made apparent to us on the day, we were only able to test with two users at a time. This was unfortunate as the initial plan was to observe 4-8 users using the table at the same time, but we were still able to obtain and discover some interesting bits of insight. 

Firstly, the users were told that the table was to be used in a learning environment, and that they were allowed to touch it and use it as they felt was natural. The two users commenced playing the 'game', and the following notes/observations were made at the time of playing the game:          

![Digital Prototype User Testing Img1](https://puu.sh/y8eUA/2864928352.png)     

Image 2           
     
![Digital Prototype User Testing Img2](https://puu.sh/y8g4g/8e76afc0d1.png)           

**> General comments:**           
> One of the boys is speaking, the other one isn't responding - very quiet           
> Getting through the game with fairly good pace, however are struggling with moving the correct cards due to laggy touchscreen         
> Seeming a bit competitive, occasionally wanting to move each other's cards into different areas without consulting       
> Had to move the cards out of the way to view the categories, forgetting categories occasionally    
> Cards unsure about, occasional communication but nothing substantial          
> Screen looked very large for just two users
> Nearer to the end now, much more dialogue before deciding to commit to pressing the button - they want to be correct                  

Several questions were informally asked upon completion of the task, and notes were taken on each, including:          
> Q: What did you think of that, guys?          
> A (both): That was fun!          
> Q: What was fun about it?          
> A (user 1): It was a fun game, I liked sorting the words. English is my favourite subject!          
> Q: And what about you, user 2?                   
> A: I thought it was good but maths is my favourite subject. I would like to play a game where the corners are numbers and you have to sum the cards up in each corner to get the right answer.       
> Q: I see, so you think you would enjoy a game that is more similar to your favourite subject at school?         
> A: Yeah, definitely!              
> Q: So you guys both have iPads, right? (Yes) Well, how did this screen feel compared to using your phone or tablets at home?          
> A: It was quite hard to move some of the cards in the right place, especially trying to turn the cards around. The iPad we have at home is much easier and much smoother.            

Please see the video at the link below of the Digital Prototype User Testing:              
[Digital Prototype User Testing](https://drive.google.com/drive/folders/0BzpCenDzhk7VYTdFSG51a3hSSms?usp=sharing)              

### Further Testing

User testing on students for engagement in other subject matters, on teachers in order to determine UI and hardware constraints, as well as software refinements are all required within the next iterations.

While students responded positively to the user interface, their engagement in other subjects such as Math, History and Science must be gauged with additional features such as the inclusion of multimedia such as pictures, sounds, and greater user interactivity. Furthermore, teachers must be user tested in order to determine the practicality of the table in classroom settings in terms of size and supervision required, as well as the software's ease of use in the administrative contexts of uploading packages and setting tasks. Finally, the software itself must go through several refinement processes to include further features such as the aforementioned as well as UI retextures, card physics, and unique key identification for user-made packages.

### Summary 
We set out to combat two common dilemmas faced by teachers. The first was the lack of interest and engagement students tend to exhibit in content-heavy core subjects such as English and the second was the difficult practicalities involved in collaborative learning. Getting students to work together and engage in collective learning can require an immense level of supervision and preparation for teachers, and disengagement further complicates the activity.

Our product ZORE aims to solve these problems by providing an innovative, interactive learning tool for teachers that will cement students' knowledge on facts from any number of academic disciplines on a collaborative platform, while ensuring that each student is actively participating. 

We believe that we have demonstrated this effectively through the user testing of our various paper and digital prototypes.