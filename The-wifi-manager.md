
### Synopsis ###

```c++
#include <Automaton.h>
#include <Atm_esp8266.h>

Atm_esp8266_wifi wifi;

char ap_ssid[] = "MySSID";
char ap_password[] = "MyPASSWORD";

void setup() {

  Serial.begin( 9600 );
  Serial.println( "Connecting to WIFI" );

  wifi.begin( ap_ssid, ap_password )
    .onChange( true, [] ( int idx, int v, int up ) {
      Serial.print( "Connected to Wifi, browse to http://" );
      Serial.println( wifi.ip() );
    });
    .onChange( false, [] ( int idx, int v, int up ) {
      Serial.println( "Lost WIFI connection" );
    }) 
    .led( BUILTIN_LED, true ) // Led indicates WIFI status
    .start();

}

void loop() {
  automaton.run();
}

```


### begin( const char ssid[], const char password[] )

Initializes the Atm_esp8266_wifi state machine and sets the SSID and WPA2 password. The connection is not made until an EVT_START event is received or the start() method gets called.

```c++
#include <Automaton.h>
#include <Atm_esp8266.h>

Atm_esp8266_wifi wifi;

void setup() {

  Serial.begin( 9600 );
  Serial.println( "Connecting to WIFI" );

  wifi.begin( "MySSID", "MyPASSWORD" )
    .onChange( true, [] ( int idx, int v, int up ) {
      Serial.print( "Connected to Wifi, browse to http://" );
      Serial.println( wifi.ip() );
    });
    .onChange( false, [] ( int idx, int v, int up ) {
      Serial.println( "Lost WIFI connection" );
    }) 
    .led( BUILTIN_LED< true )
    .start();

}

void loop() {
  automaton.run();
}

```



