
# AdGuard DNS for Android Privacy Notice

*November 30, 2026*

---

**Keynote:** This Privacy Notice explains what information we may collect, why we collect it, and how we use it. We only collect information that is necessary for AdGuard DNS for Android to function properly. We do not sell or share your personal information. We are committed to protecting your privacy and being as transparent as possible.

---

This Privacy Notice supplements the AdGuard DNS Privacy Policy available at [adguard-dns.io/privacy.html](https://adguard-dns.io/privacy.html), which provides you with the necessary information regarding terms and conditions of data processing by AdGuard.

## What data AdGuard DNS for Android may collect and when

This section explains when the app sends information to our servers and what information is involved. We collect only the minimum information necessary for the app to function properly.

### EULA screen

When you first launch the app, you are presented with the End User License Agreement (EULA) and the applicable privacy information. This screen explains the terms and conditions of using AdGuard DNS for Android and allows you to review and accept them before proceeding.

No personal data or device information is transmitted to AdGuard’s servers before you accept the EULA.

**Why we need this information:** Your acceptance confirms that you have reviewed and agreed to the terms governing your use of the app.

### Connecting a device

When you connect a device to AdGuard DNS, the app validates your Setup ID with our backend. If the Setup ID is valid, the app can create a new device or connect the current device to your AdGuard DNS configuration.

During this process, the app communicates with AdGuard’s servers and sends the information required to validate the Setup ID and register or connect the device.

This may include:

- Your Setup ID
- Device name

**Why we need this information:** We use this information to verify your AdGuard DNS configuration and associate your device with your account, allowing it to use your DNS settings.

### Device status check

The app periodically contacts AdGuard’s servers to check whether your device is still connected and to retrieve its current DNS configuration. In these requests, the app sends the names of your DNS server and device. In response, it receives the DNS server addresses and bootstrap information needed to establish the connection.

You set these DNS server and device names in the dashboard or app. They may qualify as personal data, but we do not use them to track you.

**Why we need this information:** This information allows the app to verify that your device is correctly connected to AdGuard DNS, retrieve the necessary configuration, and ensure that DNS protection works as expected.

### DNS queries

When you use AdGuard DNS for Android, your device sends DNS queries to the DNS server configured for your connection.

DNS traffic may be handled in different ways:

- Through Android’s native DNS-over-TLS (Private DNS) support
- Through a VPN connection established by the app

DNS queries are forwarded to the configured DNS resolver, which processes them according to your AdGuard DNS settings and filtering rules.

DNS query logs are not stored by default. You can enable query logging in your AdGuard DNS account. When enabled, query logs contain IP addresses truncated to the subnet level rather than full IP addresses. You can also configure the log retention period. For more information, read the section **When you are using private AdGuard DNS** in the [AdGuard DNS Privacy Policy](https://adguard-dns.io/privacy.html).

**Why we need this information:** DNS queries are necessary to translate domain names into IP addresses and apply your selected DNS filtering and protection settings.

### Local logs

AdGuard DNS for Android may generate technical logs to help diagnose connection issues and other technical problems.

When verbose logging is enabled, the app records more detailed information about its operation for diagnostic purposes. These logs are stored locally on your device and are not sent to AdGuard servers automatically.

These logs may contain sensitive information, including the domains you visit and DNS queries made by your device.

To share logs with us, you must explicitly tap *Export logs and system information* in *Settings*. If you do, AdGuard will receive the information you choose to share, which may include:

- Log file contents, potentially including domains and DNS queries
- Your email address
- App version

**Why we need this information:** Local logs help diagnose technical issues, investigate unexpected behavior, and provide support when something does not work as expected.

Logs remain stored locally on your device. Exported logs may be retained by AdGuard for no longer than 30 days. You can request their deletion at any time by emailing us at [privacy@adguard.com](mailto:privacy@adguard.com).

## Automatic crash reports and telemetry

AdGuard DNS for Android may offer you the option of sharing technical usage data and crash reports with us to help improve our service.

This option is disabled by default and is enabled only with your consent. You can withdraw your consent at any time by turning off the toggle in *Settings* → *Help improve AdGuard DNS*. We do not intend to collect personal data such as email addresses, DNS queries, or browsing history through this functionality. The data processed is limited to technical and diagnostic information. It may include device type or system-generated identifiers, e.g., app and OS versions and a temporary visitor ID, and is not used to identify you.

If enabled, we may process:

- **Usage data**, such as the names of the screens you open and the buttons you tap, a random identifier generated for your installation, the app version, your device brand and model, the OS name and version, the app and system languages, and the theme you use
- **Crash reports**, such as app version, build number, OS version, app library versions, device model, and diagnostic data related to app failures

This data does not include your Setup ID, your AdGuard DNS device ID, your IP address, your email address, or your Wi-Fi network name (SSID). It may include technical information about your device and a random identifier generated for your app installation. We do not use this data to identify or track you.

### Automatic crash reports

We use this data solely for internal analytics, diagnostics, and product improvement. We do not use third-party analytics or crash reporting services, do not sell this data, and do not use it for advertising or tracking. Where required by applicable law, we process this data on the basis of your consent.

We retain this data on our servers for no longer than 30 days. You can request their deletion at any time by emailing us at [privacy@adguard.com](privacy@adguard.com).
