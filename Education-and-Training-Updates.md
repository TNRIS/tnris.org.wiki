# Education and Training Updates

To create new fiscal year training records for https://tnris.org/education, follow these steps below which have been updated as of August 26, 2019:

### Training Classes - Updates within api.tnris.org

1. It is very important that __OLD__ training records are either deleted within https://api.tnris.org, or the Open Registration __AND__ the Public checkbox is unchecked before creating new education/training records. Otherwise there will be old training records visible on the Education page.
2. When you are ready to create new Education records on https://api.tnris.org, click Website Content --> Tnris Trainings --> then click Add Tnris Trainings in the top right of the page.
3. You are now presented with a simple form to fill out pertaining to the training class you want to add. The bold fields are __required__. Make sure and read the helper text if you are not sure of the format to input to the form.
   - __example:__ Accepted date input formats: '10/25/06', '10/25/2006', '2006-10-25'
   - __example:__ Accepted time input formats: '13:30' (military hour & minute), '02:00 PM' (12 hour clock & minute with AM/PM)
   - be sure an input the date and time as the helper text instructs. military time is the accepted format due
     to benefits within the database. 12 hour time is accepted as well when 'AM' or 'PM' is included
1. When you are finished, click Save or Save and continue editing
1. You should receive feedback if there are any issues with creating the new training record

The javascript pulls all the records from the Tnris Training table/API that have Public = true (checkbox checked). This is why it is important for all of the old training records to be deleted or updated in the api.tnris.org admin console to reflect the current training desired.

### Training Registration Link

Training Registration for users is handled through an external service provider. When filling out the form for a new training record, or updating an existing one, there is an input to hold a url for that training service providers registration page. This input is required to be filled out. The url populated in the form is sent to the tnris.org/education page front end, and used to send the user to that web page if they click the green 'Register' button for any training record.

![tnris api training form link](./images/tnris-training-link.png)

The registration link used can be the same for many records or different, depending upon how many training providers TNRIS has partnered with for that training season, and depending on how the training provider has setup their registration website.

### Training Discount
A training discount code is provided for students wishing to sign up for training through the TNRIS website. This discount code may change periodically. To change the discount code, navigate to the tnris.org code repository and follow these instructions:

1. The discount code resides in the javascript file located at `./static/js/training.js`.
2. Find `line 258` and change the string value for `var discountValue` to whatever the new discount code is.

![training.js discount code update](./images/discount-value-update.png)

3. `commit` changes and push to deploy via continuous integration.

__Note__: the discount code only shows up on the education page front-end if there are public records with registration_open = True in the api.
