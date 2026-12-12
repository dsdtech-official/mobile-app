<!-- SPDX-FileCopyrightText: 2026 DongGuan DESHIDE TECHNOLOGY CO., LTD (DSD TECH) -->
<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

# diCAN for Android

diCAN is a USB analyzer for Classic CAN and CAN FD. Connect a compatible USB CAN adapter to an Android phone or tablet to monitor bus traffic, decode signals with DBC files, and record a session for offline analysis.

## What you need

- An Android phone or tablet with USB host (OTG) support.
- A USB OTG cable or hub that supports data transfer.
- A USB CAN adapter running SLCAN (Lawicel) or candleLight (gs_usb) firmware. For CAN FD, both the adapter and its firmware must support CAN FD.

## Working with CAN traffic

- **Monitor frames.** Group traffic by CAN ID to see frame counts and the time between frames. Open an ID to inspect its frames in order, or filter traffic by ID or hexadecimal payload. Choose Listen-Only mode for passive monitoring.
- **Decode signals with DBC files.** Import multiple DBC databases and enable the ones you need. diCAN uses their signal definitions, scaling, and value tables to interpret the payload.
- **Plot live signals.** Select decoded DBC signals to chart them together. If you do not have a DBC file, define a signal by its byte or bit position and set its scale and offset. Save the chart layout for your next session.
- **Send frames.** Enter physical signal values in a DBC message and let diCAN encode the payload, or enter the frame data directly in hexadecimal. Save frequently used frames as presets or send them at a chosen interval.
- **Record and export.** Record a session on the device and review it frame by frame. Export a Vector ASC log for use with CAN tools or a CSV file for spreadsheet analysis.

## Privacy and support

Read the [diCAN for Android privacy policy](privacy/index.md). For help with the app, contact [DSD TECH support](mailto:dsd_tech@outlook.com).
