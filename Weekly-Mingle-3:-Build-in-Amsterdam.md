# Weekly mingle Build in Amsterdam

## Werkwijze 

Development presenteert aan klant 
Next.js
Vercel
Shoplift
Mammutt

## kleine cursus 

Scroll animaties:
Parallex effect => in scroll, move image in mask from top to bottom

1. Decide the active range => animatie moet beginnen onderaan scherm en stopt net bovenaan element.getBoundingClientRect() top= 0 bovenaan van het scherm 
2. Window.heigt * -1 element.height
3. Decide transform range 
4. Formula; top=20                      active range=[0,100]                                 Transform range =[0,10] (Google dit anders)