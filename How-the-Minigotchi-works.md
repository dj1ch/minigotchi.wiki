# How the Minigotchi works

It’s not your ideal deauthing hacking tool, but rather something far more complex. It’s best to run with a pwnagotchi alongside it. The minigotchi relies on the UART output through a serial shell. It will listen for activity on a certain access point in promiscuous mode(AKA monitor mode), then at times disconnect to deauth another access point. If any *pwnagotchi* beacon frames are detected, it will attempt to tell you the statistics of the pwnagotchi by attempting to get stats from the beacon frame. In between each of these actions is when the minigotchi sends its own replicated beacon frames. This will all occur in one big loop, although unlike the pwnagotchi the number of times it goes through this loop will not be recorded due to memory. 

I wanted to emphasize that this device isn't any sort of jammer, this is just a different kind of device and I do not want it to be promoted as such. If you plan on using such a device, this is not the project you should be using. Although jamming and deauthing are considered DOS(denial-of-service) attacks, jamming occurs on a different radio frequency than what WiFi and Bluetooth operate on.

### The "Setup"
This is essentially when we initialize the whitelist, channels, etc. We only run this once, most of what is done is relating to configuration.

```cpp
void setup() {
    // startup 
    Serial.begin(config.baud);
    minigotchi.start();

    // whitelist
    deauth.list();

    // channel we listen on
    raw.init(config.bssid, config.channel);
    raw.start();

    // printing board info then finishing up startup process
    minigotchi.info();
    minigotchi.finish();
}
```

### The "Loop"

This is the code that controls the cycle that the minigotchi goes through. I removed the comments I added to show the pure code for the loop function. The thing is with Arduino it has a `loop` function and a `setup` function. The loop functions repeats the set lines of code in that function over and over, while the `setup` function only runs the set of code once.

```cpp
void loop() {
    // channel cycling 
    frame.stop();
    channel.cycle();
    frame.start();
    delay(5000);

    // pwnagotchi detection
    frame.stop();
    pwnagotchi.detect();
    frame.start();
    delay(5000);
    
    // deauthing an AP
    frame.stop();
    deauth.deauth();
    frame.start();
    delay(5000);
}
```

Ideally, we add our networks to the whitelist in the `setup` function so we don't need to keep setting it over and over. The only things that should exist in the `loop` function are the tasks to be done by the minigotchi over and over. 