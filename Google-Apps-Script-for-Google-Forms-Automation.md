# gForm's checkerbox automatic update using Google Apps Script
Assume the following question from a Google Form: 

_"Which role are you applying for?"_

Usually, we set the type to `Short Answer`, but this can lead to inconsistency because candidates might enter answers in different formats (e.g., _production assistant_, _PA_, etc.). What about using a `Checkerbox` type instead? In this case, candidates must choose from the available options. However, the team would need to manually update the Google Form whenever open roles change. 

This is where scripting comes in handy!

## Purpose
My goal is to show how scripting can be easily used in Google Forms, improving user experience, and optimize team workflows.

## Implementation
1. Create a Google Sheet, "OpenRolesDoc" for example, and add a column Open Role. 


## Wrapping Up
Including scripting in a pipeline might seem complicated at first, and a manual solution may appear more practical and faster. However, we can create a user interface (UI) to make the script both usable and customizable, even without coding knowledge. Indeed, developing a set of customized Production Pipeline Tools with a UI could significantly benefit the team.

## Full Code
```javascript
function updateFormOptions() {
  // OpenRoles column value
  const column = 'A';
  // read the OpenRole column from the google sheet
  const sheet = SpreadsheetApp.getActiveSpreadsheet();
  // get sheet name
  const data = sheet.getSheetByName('OpenRoles');
  const roles = data.getRange('A2:'+column).getValues() 
                    .flat()
                    .filter(role => role); // Filter out empty cells

  // get the google form
  // gForm ID located in https://docs.google.com/forms/d/thisIsTheFormID/edit
  const formId = "1W6yr7DYIIkiGV3hpqYeTKC4HC9Y1tX3KEMulRlhIhgM";
  const form = FormApp.openById(formId);

  // get the question to update
  const questionTitle = "Which role are you applying for?";
  const item = form.getItems(FormApp.ItemType.CHECKBOX ) 
                   .find(i => i.getTitle() === questionTitle ); 

  if (!item) {
    throw new Error("Question titled " + questionTitle + " not found in the form!");
  }

  const question = item.asCheckboxItem(); 

  // update checkerbox in the form
  question.setChoiceValues(roles);
}
```