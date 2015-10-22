![Ollie](http://cdn.shopify.com/s/files/1/0170/5178/products/graphic-ollie-open-box-1_1024x1024.png?v=1441097911)

Website: http://www.sphero.com/ollie

SDKs & APIs: http://sdk.sphero.com/

## Android app
- [Ollie by Sphero](https://play.google.com/store/apps/details?id=com.orbotix.olliebysphero&hl=en)

## iOS app
- [Ollie by Sphero](https://itunes.apple.com/us/app/ollie-app/id908850579?mt=8)

# Comments

* Sam Raudabaugh | 8/29/15*

> Connecting to Ollie via official iOS/Android app was flaky at best. Attempts to connect to Ollie via [cylon-ollie node module](https://github.com/hybridgroup/cylon-ollie) were mixed.

> Using a Windows laptop, the module failed to install, stating that the OS was not supported.

> Using a OS X Yosemite laptop, the module installed and appeared to establish a connection to Ollie. However, Ollie would not respond to any commands. ([See GitHub issue](https://github.com/hybridgroup/cylon-ollie/issues/4))

> Tried using an Ubuntu VM with OS X Yosemite as the host, but VirtualBox stated that the Bluetooth adapter could not attach to the VM because it was "in use."

> For future attempts, it is suggested that users try cylon-ollie on a native Linux system.