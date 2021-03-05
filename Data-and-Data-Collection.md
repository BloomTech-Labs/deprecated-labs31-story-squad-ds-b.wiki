## **Text**

1. State of Current Data - where and how stored, retrieved

1. How Data Reflects or Differs from Target User

1. Ranking System

## **Illustrations**

1. State of Current Data - where and how stored, retrieved

1. How Data Reflects or Differs from Target User

1. Ranking System

## **Google Vision API**

The illustration endpoint uses Google vision API to moderate the submitted drawings. The stakeholders want to move away from using Google Vision, so this endpoint should be removed when we are confident in our Tesseract OCR model's performance.

## **State of Scraper(s)**

1. Labs30 used a GitHub repo to scrape Google images to train the model.  The challenge is that the scraped images do not represent the target user and are not all hand-drawn images.  Therefore the model cannot rank them appropriately, and kiddos will not receive good ability-based match-ups. 

1. Labs31 ran into IT issues documented in the Overcoming Unique Blockers section while building an illustration scraper.  It is incomplete.  There is an opportunity to either fix this one or start from scratch.  You can find it in the notebooks section of the repo.