The project is divided into three packages which includes presentationLayer, businessLayer & persistenceLayer.
presentationLayer has all the classes related to the user interface likes buttons, textviews, etc., whereas the businessLayer includes classes that handles operations related to each individual feature. And only the textNote feature is using the persistenceLayer as only this feature for the time being is interacting with dataBase which is an ArrayList of type Note. The dataBase interface includes an add() which is implemented by the textNotePL class.

Major Classes in Package Presentation Layer:
- PhotoNoteUI represents the UI of PhotoNote.
.... - displays ImageViews that are created by PhotoNoteBL
- HandWritingUI represents the UI of HandWriting. Handles creation of HandWritingView and its buttons.
- HandWritingView handles the View of the Handwriting implementation. Depends on HandWritingBL for logic.
- NoteTakerUI represents the UI of TextNote
 ...- uses EditText to capture the information for the note and the data is then passed to the textNoteBL.

Major Classes in Package Business Layer:
- PhotoNoteBL does two things:
- (1) takes data from Persistence Layer to create ImageView and set a ClickableImageBL as the ImageView's tag, and
- (2) feed the ImageView it created to PhotoNoteUI
- ClickableImageBL does two things:
- (1) this is set as a tag for all ImageViews used in PhotoNoteUI / PhotoNoteBL, and
- (2) handles onClick() operation with performClick(), which changes the size of ImageView's onClick()
- HandwritingBL handles the business logic methods from HandwritingView (changeColor, setErase for now) 
// you should continue to add description for classes that you worked on ...
- textNoteBL 
... - takes data from noteTakerUI and uses it to create note objects.



Major Classes in Package Persistence Layer:
- TextNotePL
... - implements the dataBase interface and uses the add() to add data to the ArrayList of type Note.

Domain package
consist of Note class which consists of variable to store information of type textNote
