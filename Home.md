Welcome to the Athena-Chrome-Extension wiki!

This extension was created to provide additional functionality to the programs that Florida Orthopaedic Institute uses.

The initial task was to provide a link between AthenaNet and Medview web applications.

Athenanet: https://athena.floridaortho.com
Medview: https://pacs.floridaortho.com

Selecting a patient in Athenanet messages the extension with the patient id pulled from the patient header area in Athena.

Once selected the extension will check if there is an existing chrome tab that has medview open, and open one if needed.

Using the authenticated Medview session, the extension will make an API call to Medview to pull a list of patient exams.  If the latest exam has an exam identifier that references an Athena order, following the structure of ########H18802 then it will change the url of the pacs tab to that specific exam.

Users can see other exams from the patient by pulling up the patient pane within the study.

More development to come.