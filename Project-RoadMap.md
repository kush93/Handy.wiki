As per our discussions
I was supposed to do the part for textNote, Matthias was supposed to do Photo Note feature (writing notes with taking a new photo & import existing photo / images), Ian was supposed to do the handwriting feature, Kushal was supposed to do the main page activity whereas Rahul & Kushal were supposed to do testing on the textNote feature.

The project is divided into three packages which includes presentationLayer, businessLayer & persistenceLayer.
presentationLayer has all the classes related to the user interface likes buttons, textviews,etc. whereas the businessLayer includes methods for carrying out operations related to each individual feature. And only the textNote feature is using the persistenceLayer as only this feature for the time being is interacting with dataBase which is an ArrayList of type Note. The dataBase interface includes an add() which is implemented by the textNotePL class.







