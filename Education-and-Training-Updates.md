# Education and Training Updates

To create new fiscal year training records for https://tnris.org/education, follow these steps below which have been updated as of August 26, 2019:

### Training Classes - Updates within api.tnris.org

1. It is very important that __OLD__ training records are either deleted within https://api.tnris.org, or the Open Registration __AND__ the Public checkbox is unchecked before creating new education/training records. Otherwise there will be old training records visible on the Education page.
2.  When you are ready to create new Education records on https://api.tnris.org, click Website Content --> Tnris Trainings --> then click Add Tnris Trainings in the top right of the page.
3. You are now presented with a simple form to fill out pertaining to the training class you want to add. The bold fields are __required__. Make sure and read the helper text if you are not sure of the format to input to the form.
   - __example:__ Accepted date input formats: '10/25/06', '10/25/2006', '2006-10-25'
   - __example:__ Accepted time input formats: '13:30' (military hour & minute), '02:00 PM' (12 hour clock & minute with AM/PM)
   - be sure an input the date and time as the helper text instructs. military time is the accepted format due 
     to benefits within the database. 12 hour time is accepted as well when 'AM' or 'PM' is included
1. When you are finished, click Save or Save and continue editing
1. You should receive feedback if there are any issues with creating the training record

The javascript pulls all the records from the Tnris Training table/API that have Public = true (checkbox checked). This is why it is important for all of the old training records to be deleted or updated in the api.tnris.org admin console to reflect the current training desired.

### Training Registration Link

Training Registration is handled through an external link. This link applies to all training courses available for the current fiscal year ('training season') but may change from year-to-year. If the link is to be updated for the new fiscal year set of training classes:
1. open '~tnris.org/generate-webpack-config.js'
2. scroll to the bottom and find the webpack DefinePlugin within the config object (around lines 143-152)
3. replace the value for key `TRAINING_REGISTRATION_LINK` with the new registration url wrapped inside the `JSON.stringify` method.
   - empty example: `"TRAINING_REGISTRATION_LINK": JSON.stringify("<insert link here>"),`
   - working exmpale: `"TRAINING_REGISTRATION_LINK": JSON.stringify("https://events.eply.com/TNRISTraining20192740526"),`
4. save the file
5. redeploy