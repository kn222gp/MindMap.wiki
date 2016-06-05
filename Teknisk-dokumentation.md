Applikationen är under konstruktion  
  
Git och github har använts för att hantering av kod.  
Testning har gjorts med hjälp av manuella tester medans appen byggts fram för att testa funktionalitet.  
  
Appen är byggd i Android Studio och följer därmed Android Studios uppbyggnad av xml filer med samhörande java klasser.  
Därmed ska inget annat än Android Studio behöva installeras för att fortsätta utveckla applikationen.  
Appen har tre olika aktiviteter(sidor). En för att skapa sin mindmap, en för att spara sin mindmap och en för att öppna en sparad mindmap. I dagens skede fungerar inte öppnandet av sparade mindmaps och inte heller extra kraven är uppfyllda.  
    
Klasserna som används är "MainActivity.java", "OpenMapActivity.java", "SaveMapActivity.java" och "ZoomableViewGroup.java"  
  
***MainActivity.java***  
är den klass som skapar allt i början och sköter tilläggningen av nya textvyer i huvudlayouten.  
***OpenMapActivity.java***  
är den klass som används när användaren tryckt på mapp ikonen och då får en lista med sparade mindmaps. Denna klass är under konstruktion och fungerar inte som den ska.  
***SaveMapActivity.java***  
är den klass som används när användaren tryckt på diskett ikonen och då får sätta ett namn på sin mindmap och spara den.  
***ZoomableViewGroup.java***  
är den klass som är störst och hanterar touch funktioner så som panorering, zoomning, flyttning och så vidare.  
  
Det finns en klass till som är tänkt att användas för att rita ut strecken mellan textvyerna och heter DrawView.java. Denna är under konstruktion och inte implementerad.  
