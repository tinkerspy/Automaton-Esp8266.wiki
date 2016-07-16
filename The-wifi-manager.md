* begin()
* onChange()
* led()
* start()
* trace()
* EVT_START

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
void setup() {

  wifi.begin( "MySSID", "MyPASSWORD" );

}
```

### onChange( int state, {connector}, {connector-arg} ) ###

Called whenever a WIFI connection is created or lost. The state argument is be ```true``` for a connection made and 
```false``` for a connection lost.

The connector argument can be either a component and an event or a callback.

```c++
void setup() {
  ...
  wifi.begin( ap_ssid, ap_password )
    .onChange( true, server, server.EVT_START )
    .start();

}
```

A callback can also be a lambda expression:

```c++
void disconnect( int idx, int v, int up ) {
  Serial.println( "WIFI connection lost" );
}

void setup() {
  ...
  wifi.begin( ap_ssid, ap_password )
    .onChange( true, [] ( int idx, int v, int up ) {
      Serial.println( "WIFI connection up" );
      server.start(); 
    })
    .onChange( true, disconnect )
    .start();

}
```

### onChange( {connector}, {connector-arg} ) ###

This version of the onChange() method is called whenever the wifi status changes. The new state is in the v argument.

```c++

void setup() {
  ...
  wifi.begin( ap_ssid, ap_password )
    .onChange( [] ( int idx, int v, int up ) {
      switch ( v ) {
        case 0:
          Serial.println( "WIFI connection lost" );
          break;
        case 1:
          Serial.println( "WIFI connection up" );
          break;
      } 
    })
    .start();

}
```


### led( int pin, bool activeLow ) ###

### start( void ) ###

### EVT_START ###

### trace( Stream stream ) ###
