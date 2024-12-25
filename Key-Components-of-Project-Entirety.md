## Final Poster
[Poster](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/poster/Divvy%20Poster.JPG)

## Project Management
[Project Management](https://github.com/orgs/CSC4790-Fall2024-Org/projects/12)

## Final Demo Video
[Demo Video](https://villanova-my.sharepoint.com/personal/koberm01_villanova_edu/_layouts/15/onedrive.aspx?e=5%3A2c132c7f2e714aedb875b933a4331382&sharingv2=true&fromShare=true&at=9&CT=1733877184453&OR=OWA%2DNT%2DMail&CID=4fc6b501%2D9f3a%2D66b7%2D84c4%2D2d767c7e1ed1&id=%2Fpersonal%2Fkoberm01%5Fvillanova%5Fedu%2FDocuments%2F2024%20Senior%20Projects%2F9%2DDivvy&FolderCTID=0x012000B70BE31F53831540A470AE4DBB616FA0&view=0) 

# Requirements
## 2.1 Key User Stories
| User Story | Status |
|------------------|------------------|
| As a person living with roommates, I want to be able to upload a photo of my receipt, select items by roommate, and accurately split the bill between everyone, including tax. (Shallow trench)   | Met *Shallow Trench   |
| As a user, I want to assign items to individuals and split items multiple ways   | Met   |
| As a developer, I want the code to be well documented and maintainable so that I can update the code/find issues easily.  | Deferred, need to redocument code  |
| As a user, I want the OCR to be able to read receipts of up to 100 items  | Met  |
| As a college student, I want to be able to easily send my share of the bill via venmo or zelle to my roommates.  | Met, venmo integrated  |


## Requirements Analysis Artifact
[Interview with Stakeholder](https://github.com/CSC4790-Fall2024-Org/Grocery-Receipt-App/wiki/Release-1-Documentation#7-interview-with-stakeholder)

# 5. Design
## Design Narrative
For our final marketecture diagram, we chose to switch from a vertical layout to a horizontal layout with each major component having origin and destination arrows to show the flow of our mobile app. The app first begins with a connection of our React Native code to expo go through a command line instruction and then proceeds to send a photo of a grocery receipt to an S3 Bucket (divvybucket1) to AWS Textract, an OCR tool, to pull the text off of the receipt which then gets sent back to the app. From there, the raw text is sent to a DyanmoDB to be stored and then it is sent to Google AI where Google AI outputs a json like object which is processed in our React Native code so that the user can see the list of items, assign responsibility, and then go to the venmo payment page. On the venmo payment page, they choose who paid, define their venmo receipient's address, choose the method of sending and then we send a link through the phone's default messaging app with a link to pay on venmo. When the user clicks the link, it opens venmo on their phone with the entire payment process pre-filled so all they had to do is hit pay. 

## 5.2 Design Diagram
[Diagram](https://github.com/CSC4790-Fall2024-Org/Grocery-Receipt-App/wiki/Diagram)

# 6. Implementation
## 6.1 Development Environment
[Tech Stack](https://github.com/CSC4790-Fall2024-Org/Grocery-Receipt-App/wiki/Tech-Stack)

## 6.2 Implementation Challenges
One of the biggest obstacles we ran into during implementation was getting some of the styling to work across all different devices. All 3 of our mobile devices have different widths, and the styling only worked as intended on some of the devices. We had to rewrite our styling and architecture for the summary page in order to account for this.
Another problem that we ran into was integrating Amazon Textract. AWS was something that we had never worked with before, and using Lambda functions to integrate Textract was difficult. Tutorials helped us out a lot and it took a lot of time to learn the ins and outs of AWS.

## 6.3 Code Samples
Prompt engineering was a very important part of our project. This is what we asked Google AI to do with the raw text from Textract:

```const prompt = `"extractedText":"${extractedText}"

            Using extractedText, generate a JSON object with the following structure:
    
            \`\`\`json
            {
              "items": [
                {"itemname": "string", "pricename": number, "discountamount": number},
                {"itemname": "string", "pricename": number, "discountamount": number},
                // ... more items
              ],
              "subtotal": number,
              "tax": number,
              "total": number
            }
            \`\`\`
    
            Use the provided \`extractedText\` to extract item details.  The \`itemname\` should be the product name. The \`pricename\` should be the item's original price. The \`discountamount\` should be the discount applied to that item (0 if no discount).  Accurately identify discounts, even if they are on a separate line like "2.90-". Associate discounts with the correct item based on their proximity in the text.  The \`subtotal\`, \`tax\`, and \`total\` should reflect the final calculated amounts from the receipt. There should only be ONE itemname, price, and discountamount per object.
    
            Do not include any explanatory text or code; only provide the JSON output.
            `;
```

Another code snippet that is important is the Venmo link generation:

```const createVenmoLink = (amount, note, recipient) => {

  let formattedUsername = recipient;
  
  // Check if it's a phone number (contains numbers)
  if (/\d/.test(venmoUsername)) {
      // Remove +1 prefix if it exists
      formattedUsername = formattedUsername.replace(/^\+1-?/, '');
      
      // Remove leading 1 if it exists
      formattedUsername = formattedUsername.replace(/^1-?/, '');
      
      // Get only the last 10 digits plus any dashes between them
      const digits = formattedUsername.replace(/\D/g, '').slice(-10);
      if (digits.length === 10) {
          // Keep original dashes if they exist in the correct positions
          formattedUsername = formattedUsername.slice(-12); // account for possible dashes
      }
  }
  console.log(formattedUsername);
  return `venmo://paycharge?txn=pay&recipients=${formattedUsername}&amount=${amount}&note=${encodeURIComponent(note)}`;
};
```


## 6.4 User Interface
[Photos of user interface](https://github.com/CSC4790-Fall2024-Org/Grocery-Receipt-App/wiki/User-interface-photos)

# 7. Testing
## 7.1 Test Scenarios
[Test Scenarios](https://github.com/CSC4790-Fall2024-Org/Grocery-Receipt-App/wiki/Release-3-Documentation#2-test-cases)

## 7.2 Alpha Test Results
[Alpha Tests](https://github.com/CSC4790-Fall2024-Org/Grocery-Receipt-App/wiki/Release-3-Documentation#3-alpha-testers)

## 7.3 Known Issues
[Radio button bug](https://github.com/orgs/CSC4790-Fall2024-Org/projects/12/views/1?pane=issue&itemId=90460556&issue=CSC4790-Fall2024-Org%7CGrocery-Receipt-App%7C51)
[Fake item generation bug](https://github.com/orgs/CSC4790-Fall2024-Org/projects/12/views/1?pane=issue&itemId=90460640&issue=CSC4790-Fall2024-Org%7CGrocery-Receipt-App%7C52)


# 9. Project Retrospective
## 9.1 Reflection
- What went well: Finished everything we included in our limited and ambitious scope. We made an end to end working mobile app.
- What could be improved for a future project: Less reliance on things we may have to pay for in the future (Google AI/AWS Services)
- What "lessons learned" will you carry forward with you from this experience: Before you start coding flush out how both the styling and architecture will work on a given page. Work in chunks, we first got the upload functionality then AWS Textract working then Google AI working. Doing necessary research into external tools was pivotal to our groups success when we first uploaded a receipt to ChatGPT it failed, but we kept looking for alternative solutions. Since we worked on a mobile app, factor in different screen sizes (use % in styling not fixed values!), Dribble is a great source for UI ideas. 

## 9.2 Curriculum
- Which topics were most useful for your senior project: Platform Based Computing (React Native Development/Expo Go/Passing Info Page to Page), Software Engineering (Agile Development/Teamwork), Applied Machine Learning (Implementing AI into Code) 
- Are there any additional topics you recommend for inclusion in the course: Researching and Connecting APIs to your Mobile App, 