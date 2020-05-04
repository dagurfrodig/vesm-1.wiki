ég veit ekki af hverju þú vildir tengla allt þetta er part af projects sveo ég veit ekki leið til að gefa þér tengla á mitt er með video en þu munt þurfa niðurhlaða

1. 1. þetta er 5v aflgjava sem stjórnar hversu morg volt eru nötuð en muna þarf að það tekur minnsta kosti 2 volt í burtu 
      svo 7 volt inn er það minnsta sem maaður þarf en maður getur sett inn alt að 20 volt og samt fá 5 volt
   1. gagnapinni 13 er tengdur L LEDinu 
   1. analog pinnar geta unnið sem digital pinnar plús lesið skynjara
   1. að skipta á milli 0v og 5v hversu lengi það er 5v er kallað pulse width þetta er notað til þess að fá analog með 
      digital
1. 1. ljósið mundi vera alltaf á 
   1. ef viðnámið er ekki þá er pin 2 ekki að skynja neitt svo rafmgns truflanir geta fiktað i pinnanum
   1. [video, you will have to download due to github limitations](https://github.com/dagurfrodig/vesm-1/blob/master/Circuits%20Pushbutton%20(Digital%20Input)%20_%20Tinkercad%20-%20Google%20Chrome%202020-05-04%2012-38-38.mp4)
1. 1. adc breytir 10-bit 0-1023 í digital volt 0v-5v
   1. það mundi virka fyrst að analog pinnar geta unnið sem digital pinnar
1. 1. baud þýðir bits per second og stjórnar hversu hratt serial monitor fær skilaboð ef þú breyir tölunni hægiru eða 
      gerir það hraðar 
1. 1. map(sensorValue, 0, 1023, 0, 255)); sensorvalue er inntak tölur 1 og 2 er inntakstölurnar sem er gert þannig að 
      fjarlegð þeirra er sambærileg fjarlægð tölu 3 og 4 sem er framleiðslu tölurnar og ástæðan 0-255 er að led tekur inn 
      8-bit 
1. 1. [video download github restrictions](https://github.com/dagurfrodig/vesm-1/blob/master/Circuits%20Ultrasonic%20Distance%20Sensor%20_%20Tinkercad%20-%20Google%20Chrome%202020-05-04%2014-15-25.mp4)
   1. hversu lengi það bíður með að byrja
1. 1. verkhlutfall er prosentan af pmw þegar það er 5v eða hátt tíðnin er hversu oft það er fullur cycle sv ef 
      verkhlutfallið er 25 og tíðnin 1hz þá mundi merkið vera hátt í 0.25 sekundur og látt í 0.75 sekundur ef maður hækkar 
      tíðnina upp í 10hz þá mundi merkið vera hátt í 0.025 sekundur og látt í 0.075 sekundur
   1. hertz er mælt á bylgjum á secundu þar sem tíðni er hversu marga bylgjur fara yfir ákveðin stað á ákveðnum tíma svo 
      ef bylgja fer yfir stað á háflri sekundu tíðnin er 2 á sekundu eða 2 hertz