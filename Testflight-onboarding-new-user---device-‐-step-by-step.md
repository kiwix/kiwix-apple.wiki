Apple is restrictive in a way to avoid distributing signed apps outside of the app store, therefore limiting and controlling which devices can have access to those builds. The current limit for internal testing is 100 devices.

Each new device needs to be registered with the provisioning profile, and a new build needs to be created with that provisioning profile.
In practice it means, that new users or new devices can only access new builds!

In order to add a new user / new device to Testflight the following steps needs to be taken:

- we need the apple ID email address of the user
- we need the user first + last name
- we need the Unique Device Identifier (UDID) of the user's device. 
More on how to find the device ID here:
https://support.apple.com/en-us/108037?device-type=iphone
https://help.apple.com/xcode/mac/current/en.lproj/dev93ef696c6.html
- we also need to come up with a name for the device, but it can be arbitrary, eg: "John's iPhone 16"

Once we have all the above:

1) The user needs to be added to internal testers, see here:
https://developer.apple.com/help/app-store-connect/test-a-beta-version/add-internal-testers/

2) Follow the steps to register this new device here:
https://developer.apple.com/help/account/devices/register-a-single-device/
Once done, the device will be added to the existing provisioning profile, which will be used for our NEXT build.

3) The user also needs to install the Testflight application, using their provided (above) email address.

Finally the user will be notified about new builds from then on on this device.


