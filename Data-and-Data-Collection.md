##**Text**

1. State of Current Data - where and how stored, retrieved

1. How Data Reflects or Differs from Target User

1. Ranking System

##**Illustrations**  
A previous team worked on scoring hand-drawn illustrations as a part of the “Read, Write, Draw!” activity.  Our task is to review their model and findings and integrate their work into the application flow.  Upon review, we determine that integration into the application is a relatively simple task, with no more than a few lines of code.  However, model evaluations find that results produced do not meet stakeholders’ expectations because of the state of the data. 

Web Developers use the illustration rankings produced by the model to create skill-level matchups.  Because the data the model is currently trained on does not represent the target user, the matchup pairings will only be appropriately leveled some of the time, less than 40%.  The current data represents the illustrative abilities of children of unknown ages and grades, teachers, collegiate artists, professional artists, and the artwork is not all hand-drawn.  Also included in the training dataset are anatomical drawings.  This is not reflective of a dataset in COPPA compliance.  While our training dataset does not strictly need to be in COPPA compliance.  It does need to reflect the drawings that will be presented to it by our target user.

The images hosted on and scraped from the Artsonia website represent the demographics and broad spectrum of technical ability of our target user and meet the COPPA compliance requirements of child work products.  I choose to source images from Artsonia.com because they are already in COPPA compliance.  Any student-created visible images have waivers on file from parents/guardians and are individually reviewed by teachers before posting.  I can also filter through images and collect only those with tags for 3rd, 4th, and 5th grade levels.  With hundreds of upper elementary drawing projects to source, this one site should add considerably to illustration data efficacy.  It should be noted that the scraped illustrations are strictly to train a machine learning model for an educational tool and provide a base for synthetic data generation for model training.  These images will not be public facing.

Note:  As long as the images scraped from Artsonia.com, are used only to train the model, and we do not scrape too many at one time, overburdening the Artsonia website with requests, we are operating within their documented, public-facing Artsonia Acceptable Use and Conduct Clause 12.7, 10, & 11 and Robots.txt use case for crawlers.  None of the illustrations will be published, displayed, or sold for profit.  If you decide to use another website to source images make sure to research their acceptable use and robot.txt documentation carefully to avoid infringement.  

##**Google Vision API**
Google Vision API The illustration endpoint uses Google vision API to moderate the submitted drawings. The stakeholders want to move away from using Google Vision, so this endpoint should be removed when we are confident in our Tesseract OCR model's performance.

##**State of Scraper(s)**
1. Labs30 used a GitHub repo to scrape Google images to train the model.  The challenge is that the scraped images do not represent the target user and are not all hand-drawn images.  Therefore the model cannot rank them appropriately, and kiddos will not receive leveled matchups. 

1. Labs31 ran into IT issues documented in the Overcoming Unique Blockers section while building an illustration scraper.  It is incomplete.  There is an opportunity to either fix this one or start from scratch.  You can find it in the notebooks section of the repo.

  