# gForm's checkerbox automatic update using Google Apps Script
Assume the following question from a Google Form: 

_"Which role are you applying for?"_

Usually, we set the type to `Short Answer`, but this can lead to inconsistency because candidates might enter answers in different formats (e.g., _production assistant_, _PA_, etc.). What about using a `Checkerbox` type instead? In this case, candidates must choose from the available options. However, the team would need to manually update the Google Form whenever open roles change. 

This is where scripting comes in handy!

## Purpose
My goal is to show how scripting can be easily used in Google Forms, improving user experience, and optimize team workflows.

## Implementation
1. In the Google Form, create the checkerbox question `"Which role are you applying for?"`:

![image](https://github.com/user-attachments/assets/09bc533b-f9ce-4126-a7eb-44ffb10b0719)

2. Create a Google Sheet, "OpenRolesDoc" for example, add a column named `Open Role`, and list all roles there: 

|  | A |
| ------------- | ------------- |
| 1  | Production Assistant |
| 2  | Storyboard Artist |
| 3  | FX Supervisor |

Now, rename the sheet "OpenRoles". 

3. From the Google Sheet, go to **Extensions > Apps Script** then create a new project. Open the editor and write this code:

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
                    .filter(role => role); // Filter out empty cells and ensures duplicates are removed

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

4. Save the script and click the play ▶️ button to run it. Check logs for any issue.
Now, to ensure the options update automatically whenever the Sheet changes, set up a trigger: In the Apps Script editor, go to **Triggers > Add Trigger** and set the function to `updateFormOptions` and the event type to `On edit`.

Now, `"Which role are you applying for?"` question's options in the Google Form will automatically updated whenever the values in the "Open Role" column of the Google Sheet change.

![image](https://github.com/user-attachments/assets/d1331084-7227-45a7-b78c-db752e79f857)

Note that in the case of duplicates in the Google Form, all of their options will be updated based on the Google Sheet:

![image](https://github.com/user-attachments/assets/d4121aac-2873-4ec1-98f4-9cb8479ca17f)

## Wrapping Up
Including scripting in a pipeline might seem complicated at first, and a manual solution may appear more practical and faster. However, we can create a user interface (UI) to make the script both usable and customizable, even without coding knowledge. Indeed, developing a set of customized Production Pipeline Tools with a UI could significantly benefit the team.