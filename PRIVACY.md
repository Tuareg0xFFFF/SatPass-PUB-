# Privacy Policy for SatPass Planner

Last updated: December 25, 2026

SatPass Planner predicts when satellites pass over you. It is for radio amateurs and satellite observers, on iPhone, iPad and Mac. On your device, its name is SatPass. This policy applies to the app on all three platforms.

## Summary

- SatPass collects no data for the developer. SatPass has no analytics, no ads and no account, and it does not track you.
- SatPass calculates the pass predictions on your device. Your location does not go to the developer.
- SatPass downloads public satellite data from the data server of the developer. These requests contain no personal data. The sections below give the details.
- You can send a report to AMSAT about a satellite. The report is public. SatPass sends it only when you select Send.

## The connections that SatPass makes

**The SatPass data server.** SatPass downloads orbit data, radio transmitter data and the AMSAT satellite status from `satpass-data.pages.dev`. The orbit data comes from CelesTrak, which uses data from USSPACECOM. The transmitter data comes from SatNOGS DB. The satellite status comes from AMSAT, and the status file contains no callsigns and no grid squares. The developer operates this server on Cloudflare Pages. The requests ask only for public data files and contain no data about you. Cloudflare uses the IP address of your device to send the files, as all web hosts do. The [Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/) applies. The developer does not receive or keep request logs.

**Apple Maps, when you add or edit a location.** SatPass sends the coordinates of that location to Apple to find its time zone. The [Apple privacy policy](https://www.apple.com/legal/privacy/) applies.

**Apple Maps, for the maps in SatPass.** The details of a pass show a map of the ground track. The details of a transit show a map of the center line near your location. The map of the APRS decoder shows the stations that send a position, and your location. After a packet through the ISS, it also shows the ground track of the ISS. Apple supplies the map pictures for the area that each map shows. The [Apple privacy policy](https://www.apple.com/legal/privacy/) applies.

**Directions in Apple Maps.** In the details of a transit, Directions in Maps opens the Maps app. SatPass gives the coordinates and the name of the nearest point of the center line to the Maps app. The name tells the kind of transit and the satellite. The Maps app then shows the directions to that point. The [Apple privacy policy](https://www.apple.com/legal/privacy/) applies.

**iCloud.** iCloud syncs your saved locations with their skylines and light pollution classes, your favorite satellites, your alert rules and your contact log between your devices. This data is in your private iCloud database. The developer cannot read it.

**hams.at, for rover activations (Pro).** When you open the Activations screen or the details of a pass, SatPass downloads the public list of activations from `hams.at`. The request contains no location, no callsign and no account data. hams.at sees the IP address of your device and the time. SatPass calculates on your device which activations you can work.

**AMSAT, for a report that you send.** In the form Report to AMSAT, you can tell AMSAT if you heard a satellite. SatPass sends the report only when you select Send. The report goes directly from your device to `status.amsat.org`, not through the server of the developer. It contains the mode of the satellite, what you observed, the time, your callsign and your grid square. The grid square has 4 characters if you do not change it, and you can remove it. The request also contains the name and the version of SatPass. AMSAT sees the IP address of your device. **AMSAT publishes the report on its public website. You and the developer cannot delete it.**

**Data sources that you add.** You can add an orbit data source from a web address. SatPass then downloads the data directly from that address.

**Your radio and rotator.** For radio or rotator control, SatPass connects only to the rigctld or rotctld address that you type. This address is usually a computer on your network. The system first asks for Local Network permission. On a Mac, SatPass can also control a radio and a rotator through a USB cable. SatPass then sends commands only to the port that you select, and it sends no data to a network.

**SatPass makes no other connections.**

## Your location

- SatPass uses your location to calculate which satellites pass over you, and when.
- You can type a Maidenhead grid square or coordinates. SatPass then does not need location access.
- An approximate location is sufficient. SatPass works when Precise Location is off.
- SatPass uses your location on your device. It sends location data only to Apple, for the time zone search, the maps and the directions above.
- A report to AMSAT contains the grid square that the form shows. You can change it or remove it before you select Send.

## Camera and motion sensors

- Point & Track and the skyline scan, on iPhone and iPad, show the live camera picture under their lines. SatPass shows the picture on the screen only. SatPass does not record, store or send it.
- The system asks for camera access the first time. Without camera access, Point & Track and the skyline scan show their lines on a black background.
- Point & Track and the skyline scan read the motion sensors and the compass to find the direction of the device. This occurs on your device, and SatPass sends nothing.
- The skyline scan stores numbers only: the height of the skyline in each direction, the date of the scan and the position of the scan. SatPass keeps these numbers with the saved location.

## Microphone, SSTV pictures and APRS packets

- The SSTV decoder makes pictures from the sound of your radio. The APRS decoder shows the APRS packets in the sound of your radio. Each decoder listens to the microphone or to the audio input of your device, or it reads an audio file that you select.
- The system asks for microphone access the first time. Without microphone access, the decoders read audio files only.
- SatPass decodes the sound on your device. SatPass does not record, store or send the sound.
- SatPass keeps each decoded picture on your device, with its mode, its time and the name of the satellite. SatPass does not sync the pictures through iCloud. A backup of your device can include them.
- The APRS decoder keeps the packets in memory only while its screen is open. SatPass does not save the packets.
- Share sends a picture or the text of the packets only to the app or the person that you select. Save Image puts a picture in your photo library. SatPass does not read your photo library.

## Notifications, alarms and Live Activities

The system on your device schedules the pass alerts and the pass alarms, and it shows the Live Activities. They do not go through a server.

## Calendar, shared passes and exported files

- Add to Calendar gives one pass to the calendar of the system as an event. SatPass does not read your calendar, and it does not ask for calendar access.
- Share Pass makes a text and an image card of one pass. They go only to the app or the person that you select. Save Image puts the card in your photo library.
- The text and the card show your grid square with 4 characters. They do not show the name or the coordinates of your location.
- Export ADIF makes a file of your contact log. The file goes only to the app, the folder or the person that you select.
- Export to CHIRP (Pro) makes a file of the memory channels. The file goes only to the app, the folder or the person that you select.

## The data that SatPass stores

- **On your device:** the selected location, the display settings, the radio settings and the downloaded satellite data. SatPass also keeps a copy of your next passes for the widgets.
- **On your device, for the Sked Planner:** the grid square and the name or callsign of the other station, as you typed them. SatPass sends them to no one.
- **On your device, for the contact log:** your callsign, for your next contacts and for your reports to AMSAT.
- **On your device, for the SSTV decoder:** the decoded pictures, with their mode, time and satellite.
- **On your device, for the memory channels:** the selected satellites, the number of channels, the step, the first memory and the tones.
- **On your device, for the transits:** the search radius, and the selection of the Sun, the Moon or both.
- **On your device, for the tools of Station:** the data of your antennas and receivers, your transmit power and the local radio noise. SatPass also keeps the satellite powers that you change, the selected bands and the grid square of the other station. SatPass sends this data to no one.
- **In the search index of your device:** the names of the satellites in the catalog, so that Spotlight and Siri can find them. This index contains no data about you.
- **On your device, in the system:** the pass alarms and the Live Activities that you set.
- **On your device, for the request to rate SatPass:** at most 10 dates, one number and one app version. The dates are your first start, some days of use, the last request and the last radio error. The number counts your saved contacts and tracked passes. SatPass sends this data to no one.
- **In your private iCloud database,** if iCloud is on: the saved locations, the favorite satellites, the alert rules and the contact log. A saved location can have a skyline and a light pollution class. Each contact has the callsigns and grid squares of the two stations, the time, the satellite, the frequencies, the reports and your note.

## Purchases

The App Store sells SatPass Pro and SatPass Station. Apple processes the payments. The developer does not receive your payment details. SatPass checks your purchases with Apple, on your device.

## Apple analytics

The App Store supplies purchases and updates. You can choose to share analytics with app developers. If you do, Apple can send crash reports and total usage numbers to the developer. You can stop this in the Apple settings:

- iPhone and iPad: Settings › Privacy & Security › Analytics & Improvements.
- Mac: System Settings › Privacy & Security › Analytics & Improvements.

## Delete your data

- When you delete a location, a favorite, an alert rule or a contact, SatPass removes it from your device and from your iCloud database. SatPass also removes the skyline of that location.
- When you remove a pass alarm or a Live Activity in SatPass, the system removes it from your device.
- When you delete an SSTV picture, SatPass removes it from your device.
- SatPass cannot delete a report that AMSAT accepted. If you send a new report for the same satellite in the same period of 15 minutes, only the new report counts. AMSAT keeps the first report.
- When you delete the app, the system removes its data from the device.
- To remove the SatPass data from iCloud on all devices, use these settings:
  - iPhone and iPad: Settings › your name › iCloud › Manage Account Storage.
  - Mac: System Settings › your name › iCloud › Manage.

## Children

SatPass collects no data for the developer from any person. This includes children under 13. A report to AMSAT needs the callsign of a radio amateur.

## Changes to this policy

The developer puts each change on this page, with a new date.

## Contact

For questions about this policy, open an issue at https://github.com/Tuareg0xFFFF/SatPass-PUB-/issues.
