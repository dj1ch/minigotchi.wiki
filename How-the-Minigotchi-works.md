# How the Minigotchi works

It’s not your ideal deauthing hacking tool, rather something far more complex. It’s best run with a pwnagotchi alongside it. The minigotchi relies on the IDE/serial shell for communication through logs. It will listen for activity on a certain access point in promiscuous mode(AKA monitor mode), and will send serialized JSON data frames(essentially *pwnagotchi*-like packets/frames) to that network, while at the same time scanning for a pwnagotchi on that network... It will also search for more access points and deauth them. This will all occur in one big loop, although unlike the pwnagotchi the amount of times it goes through this loop will not be recorded due to memory. 

I just wanted to emphasize that this device isn't any sort of jammer, this is just a different kind of device and I do not want it to be promoted as such. If you plan on using such a device, this is not the project you should be using. 

### The "Loop"

This is the code that controls the cycle that the minigotchi goes through. I removed the comments I added to show the pure code for the loop function. The thing is with Arduino it has a `loop` function and a `setup` function. The loop functions repeats the set lines of code in that function over and over, while the `setup` function only runs the set of code once.

```cpp
void loop() {
    channelHandler.cycleChannels();
    pwnagotchi.detectAndHandle();
    delay(5000); 

    raw.stop();

    packetSender.spamJson(); 
    delay(5000);

    deauthAttack.selectAP();
    deauthAttack.startDeauth();
    delay(5000);

    raw.start();
}
```

Ideally, we add our networks to the whitelist in the `setup` function so we don't need to keep setting it over and over. The only things that should exist in the `loop` function is the tasks to be done by the minigotchi over and over. 