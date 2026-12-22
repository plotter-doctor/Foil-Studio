# Foil Studio privacy policy

Updated 21 December 2026.

Publisher: **PAWEŁ RATAŃCZUK INTEGRATEIT**. Support and privacy contact: [pratanczuk@gmail.com](mailto:pratanczuk@gmail.com).

## Scope

This policy describes the Android Foil Studio application, package `com.foilstudio.independent.foil_mobile`. It does not describe GitHub, Google Play, a document-provider service, or the connected plotter's own independent practices.

## Artwork and local settings

Foil Studio processes artwork, project files, imported images, material/tool/mat presets, and connection settings to provide design and plotter-control features. Projects, recovery data, and settings may be stored in the application's private local workspace. The inspected application does not include an app account, advertising SDK, analytics SDK, or an application-operated cloud upload service.

Opening or saving a document uses the Android document picker. The app receives access to the document you select. If you choose a cloud-backed document provider, that provider may transfer and store the document according to its own policies and your settings.

## Camera access

Foil Studio requests Android camera permission when needed for photo import or USB camera alignment. Direct USB camera access also requires permission for the selected USB device. You can decline and still open image files or align marks manually without a camera.

For photo import, Foil Studio opens an installed camera application and receives the photo through a temporary file in its private cache. Foil Studio deletes the file after reading it or when you cancel. If the process is interrupted, the next camera import clears leftover files. A photo you add can be included in saved projects and local recovery data.

If you choose USB camera alignment in Manual Print & Cut, Foil Studio processes frames from the external camera in memory on your device. It uses them for live preview, knife-axis calibration and mark detection. Foil Studio does not save or transmit the preview frames or camera calibration. The measured mark positions affect the toolpaths sent to your plotter.

## Plotter connections

The app accesses device names/identifiers and connection endpoints as needed to list, select, and communicate with supported Bluetooth or USB devices and TCP controllers. When you start a job or issue a machine command, it sends toolpaths derived from your artwork and machine-control commands to the controller you choose and receives status and error responses. Your chosen controller may process or retain these commands according to its firmware. These operations are not transfers to an application-operated analytics service.

Demo mode uses only an in-memory virtual plotter; it does not connect to a device or transmit job commands over a network.

Bluetooth access may require Android's Nearby devices permission. USB access requires permission for the selected device. Network permission enables TCP connections. Permission can be managed in Android settings, though disabling it may prevent the corresponding feature from working.

TCP connections are not authenticated or encrypted. Use only a trusted local network. Do not embed personal or sensitive information in designs sent over this connection, and do not expose the controller port to the Internet.

## Purchases and external services

Google Play Billing handles the one-time Basic unlock and Pro subscriptions. The app requests product prices and purchase status from Google Play, acknowledges completed purchases, and keeps signed purchase receipts (including purchase tokens) in private app storage to restore access. It does not send artwork to Google Play or operate its own billing server. Google Play and its SDK may process purchase, app and device information to provide billing and prevent fraud, according to [Google's privacy policy](https://policies.google.com/privacy). The app does not request your payment-card details. Installed document providers, camera applications, controller firmware, and GitHub have their own practices outside this application's control.

## Retention and deletion

Local settings and recovery/project data remain until replaced or deleted, or until Android clears the application's data. Clearing storage or uninstalling removes private app data subject to Android behaviour. The app disables Android backup of its private data in its configuration. Exported documents, external-provider copies, and copies you made separately are not deleted by uninstalling: remove them through their respective file or service controls.

## Support and contact

For support or privacy questions, contact [pratanczuk@gmail.com](mailto:pratanczuk@gmail.com). Use this email rather than a public issue for privacy requests. Do not send passwords or payment-card details.

The app offers **Report a plotter problem** and **Request a new plotter**. You enter the description and review a JSON report before saving or sharing it. Problem reports can include bounded metadata from the current app session: selected model/protocol, connection and transfer states, counters, acknowledgements, error categories and app/Android versions. Automatic diagnostics exclude device addresses, raw controller commands/replies, artwork and purchase data. This metadata remains in memory until the app closes unless you create a report. No report is uploaded automatically.

Attaching the complete current project is optional and off by default. A project can contain names, text, photographs and imported artwork; enable this only if you want support to receive them. User-entered descriptions and links are included as entered. Sharing opens Android's chooser with an attachment and the support email address; you choose the receiving application and complete sending there. Review the recipient and attachment. A locally saved report has not been sent. Private share attachments are kept in the app cache; the next sharing operation removes cached reports older than seven days and keeps at most twenty reports. Android may clear this cache earlier. Copies saved or sent through another app follow that app's retention practices.

Support email correspondence is used to respond to your request and is deleted within 12 months after the request is resolved, unless longer retention is legally required. This includes the email address, message contents, and any attachments you choose to send. To request earlier deletion, contact the privacy address above.

Public technical questions may also be submitted through [the repository's issue tracker](https://github.com/plotter-doctor/Foil-Studio/issues). GitHub issues are public; do not include personal or sensitive information. The support-email retention period does not apply to public GitHub issues, which are managed separately through GitHub.

## Changes

Updates to this policy will appear at this address with a revised effective date. Material changes in app data handling will also be reflected in the app's disclosures.
