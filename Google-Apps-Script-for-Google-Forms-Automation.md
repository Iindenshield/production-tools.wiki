# gForm's checkerbox automatic update using Google Apps Script
Assume the following question from a Google Form: "Which role are you applying for?".


## Purpose
My goal is 

## Implementation
1. Create a Google Sheet, "OpenRolesDoc" for example, and add a column Open Role. 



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