#Test
---  
###Testspecifikation  
* T1 - Inputfält finns och tangentbord kommer fram när användare trycker på detta fält.
* T2 - Text läggs till i layouten när "add"-knappen trycks.
* T3 - Hålls finger på en textvy och drar ska textvy flyttas med fingret position.
* T4 - Hålls finger på layouten och drar ska alla textvyer flyttas tillsammans.
* T5 - Hålls två fingrar på layout och drar dessa emot eller från varandra ska det zoomas in respektive ut.

###Testrapport  
|TestID |KravID |Testtyp |Förväntat utfall|Resultat |Status |Kommentar |Datum |
|-------|-------|--------|----------------|---------|-------|----------|------|
|T1 |BK1 |Manuellt |Inputfält finns och tangentbord kommer fram när användare trycker på detta fält |Tangentbord kommer fram när användare trycker på inputfältet |Klar|...|19-04-2016|  
|T2 |BK2 |Manuellt |Text läggs till i layouten när "add"-knappen trycks |Textvy läggs till utan detaljer på layout|Klar|...|19-04-2016|  
|T3 |BK3 |Manuellt |Hålls finger på en textvy och drar ska textvy flyttas med fingret position |Appen krashar när finger hålls nere på tillagd textvy |Fail|Se över kod för onTouch metoden|20-04-2016|  
|T4 |BK4 |Manuellt | | | |...| |  
|T5 |BK5 |Manuellt | | | |...| |  
---  

#Krav
---  
###Baskrav
* BK1 - Man ska enkelt och snabbt kunna börja skriva sin text.
* BK2 - Det ska enkelt gå att få ut denna text till ett, vad jag vill kalla det, “block”.
* BK3 - Man ska kunna flytta runt alla sina “block” och lägga dom vart man vill på “whiteboard”-ytan.
* BK4 - Man ska enkelt kunna länka ihop olika “block”.
* BK5 - Man ska kunna spara sin mind map lokalt på telefonen.

###Extra krav
* EK1 - Man ska kunna dela sin mindmap så att flera personer kan vara inne på samma mindmap och ändra i den tillsammans, tänk google docs.  
* EK2 - Synkning mot google för att kunna fortsätta där man slutade fast på en annan enhet.

--- 


