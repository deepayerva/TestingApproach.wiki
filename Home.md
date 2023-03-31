Answers to Question 1: Please find the answer to the questions in bold
1.	Using the database and the GUI, how would you test the functionality of this form?
** I will do a comparison tests, Is GUI showing the relevant results from database changes(crud operations)**
2.	What tests would you perform to test the operations supported by the “Maintain currencies” form?
** Data Driven Tests :API Integration and UI Tests (as this application deals with multiple currencies) Validation Testing: Looking for the fields not accepting NaN or strings or some other not supported data types Accessibility Testing: Scope to use this application world wide with a different range of levels using WCAG latest guidelines. Server Performance Tests: It can be used by many concurrent users at a time, so looking for system behaviour on different loads and monitoring resources on server side. Client side Performance Tests: To Verify UI level/client level performance is okay**
3.	What tests would you perform to test the operations supported by the “Maintain commission rates” form?
 ****I will do a simple comparison tests between manually calculated rates (using the commission parameters) with the application results for sure****
4.	What tests would you perform on the form above to test accessibility?
 **Making sure application works with screen readers, speech recognition software, screen magnification and more**
5.	If you were automating the testing of this form for regression test purposes, what would you hope the developer had done to make the automation easier? 
**Adding unique Identifiers or names to controls in the form design, will help the automation testing in making less flaky tests and high speed maintainable tests.**
6.	If this application were used internationally, what further tests would you perform?
** Mainly User Acceptance Tests on UI level (meaningful icons for UI controls) Translation Testing: If the application allows the user to select different languages Accessibility Testing: For different levels of accessibility users**
7.	The screenshot of the form above shows immediately apparent user interface issues (you may have mentioned some of these in previous answers)? **Form UI is having spelling mistakes, Application is using old UI design which is not pleasing enough for the User**

