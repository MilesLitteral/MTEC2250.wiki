# LINUX PORTION - ATHEROS 9331

This Code is for the screen


     #include <SPI.h>
     #include <TFT.h>
     #include <Bridge.h>
     #include <Temboo.h>

     #define TEMBOO_ACCOUNT "ACCOUNT_NAME"  // your Temboo account name 
     #define TEMBOO_APP_KEY_NAME "APP_NAME"  // your Temboo app 
     #define TEMBOO_APP_KEY  "APP_KEY"  //Temboo Key

     #define cs 10
     #define dc 9
     #define rst 8

     TFT TFTscreen = TFT(cs,dc,rst);
     char sensorPrintout[4];


     void setup() {
       // put your setup code here, to run once:
       TFTscreen.begin();
       TFTscreen.background(0,0,0);
       TFTscreen.stroke(255,255,255);
       TFTscreen.setTextSize(2);
       TFTscreen.text("Sensor Value : ",0,0);
       TFTscreen.setTextSize(5);

    //Temboo Connectivity to get weather.
    TembooSession session = new TembooSession(username, appName, key);

    GetWeatherByAddress getWeatherByAddressChoreo = new GetWeatherByAddress(session);

    // Get an InputSet object for the choreo
    GetWeatherByAddressInputSet getWeatherByAddressInputs = getWeatherByAddressChoreo.newInputSet();

    // Execute Choreo
    GetWeatherByAddressResultSet getWeatherByAddressResults =         getWeatherByAddressChoreo.execute(getWeatherByAddressInputs);
       }

     void loop() {
       // put your main code here, to run repeatedly:
       String sensorVal = String(getWeatherByAddressResults);
       sensorVal.toCharArray(sensorPrintout, 4);
       TFTscreen.stroke(255,255,255);
       TFTscreen.text(sensorPrintout, 0, 20);
       delay(250);
       TFTscreen.stroke(0,0,0);
       TFTscreen.text(sensorPrintout, 0, 20);
       } 

This code is for setting the system's mode itself
  
    HttpClient DClient;
    DSetting CurrentSetting;
    CurrentSetting = GUIInput.getUserSetting();
    
    if(CurrentSetting = CurrentSetting.BLOG)
    {
      DClient.get(blog http in SD);
    }
    if(CurrentSetting = CurrentSetting.TOWER)
    {
      DClient.get(login http in SD for WiFi);
    }
    if(CurrentSetting = CurrentSetting.GPS)
    {
      DClient.get(Http with GPS information on SD);
    }
    if(CurrentSetting = CurrentSetting.CONTAINER)
    {
      DClient.get(Http for filesystem on SD);
    }




## HARDWARE PORTION - ATMEGA32U4
    Bridge.Begin()
    DD.Begin()




