# How the Minigotchi works

It’s not your ideal deauthing hacking tool, but rather something far more complex. It’s best to run with a pwnagotchi alongside it. The minigotchi relies on the UART output through a serial shell. It will listen for activity on a certain access point in promiscuous mode(AKA monitor mode), then at times disconnect to deauth another access point. If any *pwnagotchi* beacon frames are detected, it will attempt to tell you the statistics of the pwnagotchi by attempting to get stats from the beacon frame. In between each of these actions is when the minigotchi sends its own replicated beacon frames. This will all occur in one big loop, although unlike the pwnagotchi the number of times it goes through this loop will not be recorded due to memory. 

I wanted to emphasize that this device isn't any sort of jammer, this is just a different kind of device and I do not want it to be promoted as such. If you plan on using such a device, this is not the project you should be using. Although jamming and deauthing are considered DOS(denial-of-service) attacks, jamming occurs on a different radio frequency than what WiFi and Bluetooth operate on.

### The "Setup"
This is essentially when we initialize the whitelist, channels, etc. We only run this once, most of what is done is related to configuration.

```cpp
void setup() {
    Serial.begin(config.baud);
    minigotchi.boot();
}
```

The `Minigotchi` class handles the bootup(in the object `Minigotchi::boot()`)

```cpp
void Minigotchi::boot() {
    Display::startScreen();
    Serial.println(" ");
    Serial.println("(^-^) Hi, I'm Minigotchi, your pwnagotchi's best friend!");
    Display::cleanDisplayFace("(^-^)");
    Display::attachSmallText("Hi,       I'm Minigotchi");
    Serial.println(" ");
    Serial.println("('-') You can edit my configuration parameters in config.cpp!");
    Serial.println(" ");
    delay(2500);
    Display::cleanDisplayFace("('-')");
    Display::attachSmallText("Edit my config.cpp!");
    delay(2500);
    Serial.println("(>-<) Starting now...");
    Serial.println(" ");
    Display::cleanDisplayFace("(>-<)");
    Display::attachSmallText("Starting  now");
    delay(1000);
    Serial.println("################################################");
    Serial.println("#                BOOTUP PROCESS                #");
    Serial.println("################################################");
    Serial.println(" ");
    Frame::start();
    Deauth::list();
    Channel::init(Config::channel);
    Minigotchi::info();
    Minigotchi::finish();
}
```

We do a lot of initialization, which includes starting the screen, configuring the whitelist, printing machine info, etc.

### The "Loop"

This is the code that controls the cycle that the minigotchi goes through. I removed the comments I added to show the pure code for the loop function. The thing is with Arduino it has a `loop` function and a `setup` function. The loop functions repeats the set lines of code in that function over and over, while the `setup` function only runs the set of code once.

```cpp
void loop() {
    minigotchi.cycle();
    delay(5000);

    minigotchi.detect();
    delay(5000);

    minigotchi.deauth();
    delay(5000);
}
```

The `Minigotchi` class handles it as so:

```cpp
void Minigotchi::cycle() {
    Frame::stop();
    Channel::cycle();
    Frame::start();
}

void Minigotchi::detect() {
    Frame::stop();
    Pwnagotchi::detect();
    Frame::start();
}

void Minigotchi::deauth() {
    Frame::stop();
    Deauth::deauth();
    Frame::start();
}
```

We use `Frame::start()` and `Frame::stop()` to send Minigotchi advertisements/beacon frames to try to attract the attention of a Pwnagotchi. 

Ideally, we add our networks to the whitelist in the `boot` function so we don't need to keep setting it over and over. The only things that should exist in the `loop` function are the tasks to be done by the minigotchi over and over.