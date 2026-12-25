# SatPass Planner Support

SatPass Planner predicts satellite passes on iPhone, iPad and Mac. It also gives Doppler tuning and radio control for radio amateurs. On your device, its name is SatPass. This page tells you how to find help, report a problem or ask for a feature.

Last updated: December 25, 2026

## Help

Open an issue on GitHub:

**https://github.com/Tuareg0xFFFF/SatPass-PUB-/issues**

## Checks to do before you open an issue

1. **The passes are not correct, or some passes are not shown.**
   - Check your location in Settings. Also check its time zone.
   - Check the minimum elevation in Settings. SatPass does not show passes with a lower maximum elevation.
   - Look at **Orbit data** at the top of the pass list. If it shows Stale or Expired, connect to the internet and select Refresh.
2. **The alerts do not arrive.**
   - Make sure that notifications for SatPass are on in the system Settings.
   - Make sure that alerts are on for this device in Settings › Alerts. Each device has its own switch. Thus your iPhone, iPad and Mac do not all give an alert for the same pass.
3. **Radio or rotator control through the network does not connect.**
   - Make sure that rigctld or rotctld runs and that this device can connect to it. Try the address and the port from a different computer.
   - On iPhone and iPad, make sure that Local Network access for SatPass is on in the system Settings › Privacy & Security.
   - On a Mac, make sure that Local Network access for SatPass is on in System Settings › Privacy & Security › Local Network.
4. **USB radio control on a Mac does not work.**
   - CAUTION: Set the radio menu items USB SEND and USB Keying to OFF. If they use DTR or RTS, the radio can transmit for a moment when SatPass opens the port.
   - In Settings › Radio and Rotator, set Connection to USB cable. Then select the port. If the port is not in the list, select Refresh.
   - Set the CI-V address and the baud rate to the values in the radio menu.
   - If SatPass does not tune the receiver, set split to off on the radio.
   - Close other apps that use the port.
   - Then select Test Connection.
5. Make sure that you have the latest version of SatPass from the App Store.

## Report a problem

Include this data:

- **The SatPass version:** Settings › Acknowledgements, at the bottom.
- **The device and the system:** the device model, and the iOS, iPadOS or macOS version.
- **The satellite and the pass,** for a problem with a prediction: the name or NORAD number of the satellite, and the date and time.
- **For radio control:** the radio model, the rotator model and the connection (network or USB cable). For a network connection, also give the Hamlib version (`rigctld --version`). For a USB cable, also give the CI-V address and the baud rate.
- **The steps that cause the problem,** the result that you expected and the result that you saw.
- **Screenshots or a screen video,** if they help.

Do **not** put your exact home location or your network addresses in a public issue. A nearby town or a 4-character grid square is sufficient.

## Frequently asked questions

**The accuracy of the predictions.**
SatPass uses the standard SGP4 orbit model. The orbit data is usually less than one day old. Each pass shows a ± time error, and this error increases as the data becomes older. With new data, the times are usually correct to a few seconds.

**Offline use.**
SatPass works offline. It predicts on your device from the last orbit data that it downloaded. It also shows the age of that data.

**The radios that SatPass can control.**
SatPass can control all radios and rotators that Hamlib supports. It connects to rigctld and rotctld on a computer on your network. On a Mac, SatPass can also control an Icom CI-V radio and a GS-232 rotator through a USB cable, with no other software. Through the cable, SatPass sets the transmit frequency only on an IC-9700, an IC-9100 or an IC-910H in satellite mode. With the IC-705 and other Icom radios, it tunes the receiver while split is off. For two-way contacts with these radios, use rigctld. Radio control is part of SatPass Pro.

**The price of Pro.**
SatPass Pro costs US $2.99 each year, or US $9.99 one time. The App Store shows the price in your currency. Both options are for iPhone, iPad and Mac. Both options work with Family Sharing.

**The price of Station.**
SatPass Station costs US $39.99 one time. It includes all of Pro and three more tools: the EME planner, the meteor scatter planner and the link margin. If you have Pro Lifetime, the upgrade costs US $29.99. The App Store shows the price in your currency. Station is for iPhone, iPad and Mac, and it works with Family Sharing. Each device needs version 1.3 or later.

Version 1.3 is available for iPhone and iPad. The Mac version will follow. Until then, a Mac does not unlock the functions of Station or Pro from a Station purchase.

**An annual subscription and Station.**
Station does not stop an annual subscription. If you have the two, cancel the subscription in Settings › SatPass Pro › Manage Subscription.

**The accuracy of the link margin and of the EME signal.**
The values are approximate. An error of 5 to 10 dB is typical, because the satellite power and the local noise are usually not known.

**The antenna control on the Moon.**
CAUTION: Before you start the control, make sure that the antenna can move freely. Stay near the antenna during the control. If SatPass does not run for more than one minute, the control stops. Then start it again.

**The sources of the data.**
The orbit data comes from CelesTrak, which uses data from USSPACECOM. The radio transmitter data comes from SatNOGS DB (CC BY-SA 4.0). Satellite status data: AMSAT, https://status.amsat.org (CC BY 4.0). SatPass summarizes the reports. Refer to Settings › Acknowledgements.

**The AMSAT status of a satellite.**
Radio amateurs tell AMSAT which satellites they heard. SatPass shows a summary of the reports of the last 24 hours. The status is not a measurement by SatPass, and it can be different at your location. SatPass shows no status for a satellite that AMSAT does not know.

**A report to AMSAT.**
CAUTION: AMSAT publishes each report with your callsign, your grid square and the time. SatPass and the developer cannot delete it. Report only what you observed. To correct a report, send a new one in the same period of 15 minutes. AMSAT does not accept some callsigns that are correct, for example W1A. SatPass cannot change this.

**Your data.**
SatPass sends no personal data to the developer. A report to AMSAT goes directly to AMSAT, and only when you select Send. Refer to the [privacy policy](PRIVACY.md).

## Feature requests

Open an issue. Start its title with "Feature request:". Then tell what you want to do.

## Privacy

Refer to [PRIVACY.md](PRIVACY.md) for the privacy policy.
