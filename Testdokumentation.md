#Test
---  
###Testspecifikation  
* T1 - Inputfält finns och tangentbord kommer fram när användare trycker på detta fält.
* T2 - Text läggs till i layouten när "add"-knappen trycks.
* T3 - Hålls finger på en textvy och drar ska textvy flyttas med fingret position.
* T4 - Hålls finger på layouten och drar ska alla textvyer flyttas tillsammans.
* T5 - Hålls två fingrar på layout och drar dessa emot eller från varandra ska det zoomas in respektive ut.
* T6 - Trycker användaren på diskett ikonen ska en ny sida visas.  
* T7 - Trycker användaren på "save" ska filen sparas med det satta namnet.


###Testrapport 
Pass = ✓ Fail = ✗  

#####19-04-2016  
|TestID |KravID |Testtyp |Förväntat utfall|Resultat |Status | 
|-------|-------|--------|----------------|---------|-------|  
|T1 |BK1 |Manuellt |Inputfält finns och tangentbord kommer fram när användare trycker på detta fält |Tangentbord kommer fram när användare trycker på inputfältet |✓ |  
|T2 |BK2 |Manuellt |Text läggs till i layouten när "add"-knappen trycks |Textvy läggs till utan detaljer på layout|✓ |19-04-2016|  
 
#####20-04-2016  
|TestID |KravID |Testtyp |Förväntat utfall|Resultat |Status | 
|-------|-------|--------|----------------|---------|-------|  
|T1 |BK1 |Manuellt |Inputfält finns och tangentbord kommer fram när användare trycker på detta fält |Tangentbord kommer fram när användare trycker på inputfältet |✓ |  
|T2 |BK2 |Manuellt |Text läggs till i layouten när "add"-knappen trycks |Textvy läggs till utan detaljer på layout|✓ |19-04-2016|  
|T3 |BK3 |Manuellt |Hålls finger på en textvy och drar ska textvy flyttas med fingret position |Appen krashar när finger hålls nere på tillagd textvy |✗ |

#####29-04-2016  
|TestID |KravID |Testtyp |Förväntat utfall|Resultat |Status | 
|-------|-------|--------|----------------|---------|-------|  
|T1 |BK1 |Manuellt |Inputfält finns och tangentbord kommer fram när användare trycker på detta fält |Tangentbord kommer fram när användare trycker på inputfältet |✓ |  
|T2 |BK2 |Manuellt |Text läggs till i layouten när "add"-knappen trycks |Textvy läggs till utan detaljer på layout|✓ |   
|T3 |BK3 |Manuellt |Hålls finger på en textvy och drar ska textvy flyttas med fingret position |Textvyen flyttas med fingret |✓ |
|T4 |EK1 |Manuellt |Dras fingret över layouten panoreras allt tillsammans. |Inget händer |✗ |  
|T5 |EK2 |Manuellt |Dras fingrar till varandra zoomas layouten ut. Dras fingrar från varandra zoomas layouten ut |Appen krashar |✗ |  

#####09-05-2016  
|TestID |KravID |Testtyp |Förväntat utfall|Resultat |Status | 
|-------|-------|--------|----------------|---------|-------|  
|T1 |BK1 |Manuellt |Inputfält finns och tangentbord kommer fram när användare trycker på detta fält |Tangentbord kommer fram när användare trycker på inputfältet |✓ |  
|T2 |BK2 |Manuellt |Text läggs till i layouten när "add"-knappen trycks |Textvy läggs till utan detaljer på layout|✓ |   
|T3 |BK3 |Manuellt |Hålls finger på en textvy och drar ska textvy flyttas med fingret position |Buggar då det blir kollision med den andra touchfunktionen |✗ |
|T4 |EK1 |Manuellt |Dras fingret över layouten panoreras allt tillsammans. |Panoreringen funkar som den ska. |✓ |  
|T5 |EK2 |Manuellt |Dras fingrar till varandra zoomas layouten ut. Dras fingrar från varandra zoomas layouten ut |Zoomen funkar som den ska.| ✓ |

#####13-05-2016  
|TestID |KravID |Testtyp |Förväntat utfall|Resultat |Status | 
|-------|-------|--------|----------------|---------|-------|  
|T1 |BK1 |Manuellt |Inputfält finns och tangentbord kommer fram när användare trycker på detta fält |Tangentbord kommer fram när användare trycker på inputfältet |✓ |  
|T2 |BK2 |Manuellt |Text läggs till i layouten när "add"-knappen trycks |Textvy läggs till utan detaljer på layout|✓ |   
|T3 |BK3 |Manuellt |Hålls finger på en textvy och drar ska textvy flyttas med fingret position |Textvyen flyttas som den ska efter fingret. |✓ |
|T4 |EK1 |Manuellt |Dras fingret över layouten panoreras allt tillsammans. |Panoreringen funkar som den ska. |✓ |  
|T5 |EK2 |Manuellt |Dras fingrar till varandra zoomas layouten ut. Dras fingrar från varandra zoomas layouten ut |Zoomen funkar som den ska.| ✓ |

#####28-05-2016  
|TestID |KravID |Testtyp |Förväntat utfall|Resultat |Status | 
|-------|-------|--------|----------------|---------|-------|  
|T1 |BK1 |Manuellt |Inputfält finns och tangentbord kommer fram när användare trycker på detta fält |Tangentbord kommer fram när användare trycker på inputfältet |✓ |  
|T2 |BK2 |Manuellt |Text läggs till i layouten när "add"-knappen trycks |Textvy läggs till utan detaljer på layout|✓ |   
|T3 |BK3 |Manuellt |Hålls finger på en textvy och drar ska textvy flyttas med fingret position |Textvyen flyttas som den ska efter fingret. |✓ |
|T4 |EK1 |Manuellt |Dras fingret över layouten panoreras allt tillsammans. |Panoreringen funkar som den ska. |✓ |  
|T5 |EK2 |Manuellt |Dras fingrar till varandra zoomas layouten ut. Dras fingrar från varandra zoomas layouten ut |Zoomen funkar som den ska.| ✓ |
|T5 |BK5 |Manuellt |Trycker användaren på "Save" ska layouten sparas på lokalt utrymme i telefonen. |Filen sparas med det satta namnet. | ✓ |
---  



