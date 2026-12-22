# Network and Errors

Applications and websites: [Test Data](../test_data.md).

## Opening a page offline and restoring the connection

### Steps

1. Open a website.
2. Disconnect the device from the internet.
3. Follow a link to a page that has not been opened before.
4. Restore the internet connection and reload the page.

### Expected Result

- A connection error message is displayed while offline.
- The requested page opens after the connection is restored.

---

## Switching between Wi-Fi and mobile data

### Preconditions

- Wi-Fi and mobile data are available.

### Steps

1. Open a website over Wi-Fi.
2. Turn off Wi-Fi and wait for the device to connect to mobile data.
3. Navigate to another page on the website.
4. Reconnect to Wi-Fi and open another page on the website.

### Expected Result

- New pages open after each network switch.

---

## Loss of internet connection during a download

### Preconditions

- A file is available that takes long enough to download to allow time to disconnect from the internet.

### Steps

1. Start downloading the file.
2. Disconnect from the internet before the download finishes.
3. Open `Downloads` and check the download status.
4. Restore the internet connection.
5. Resume or restart the download if it does not resume automatically.
6. Wait for the download to finish and open the file.

### Expected Result

- The incomplete download is not shown as a successfully downloaded file.
- The file can be downloaded and opened after the internet connection is restored.

---

## Switching networks during a download

### Preconditions

- Wi-Fi and mobile data are available.
- A file is available that takes long enough to download to allow time to switch networks.

### Steps

1. Connect to Wi-Fi and start downloading the file.
2. Turn off Wi-Fi and wait for the device to connect to mobile data.
3. Open `Downloads` and check the download status.
4. Resume or restart the download if needed.
5. Wait for the download to finish and open the file.

### Expected Result

- The incomplete download is not shown as a successfully downloaded file.
- The file can be downloaded and opened after the network switch.

---

## Revoking and restoring the Network permission

### Steps

1. Open a website in Vanadium.
2. In Android settings, revoke the `Network` permission for Vanadium.
3. Return to the browser and open a page that has not been visited before.
4. In Android settings, grant `Network` to Vanadium again.
5. Return to the browser and reload the page.

### Expected Result

- New pages do not load while the permission is revoked.
- The requested page opens after the permission is granted again.

---

## Correcting an invalid website address

### Steps

1. Enter a nonexistent address in the address bar, for example, `https://example.invalid`.
2. Wait for the error message.
3. Correct the address to a working one, for example, `https://example.com`, and open the website.

### Expected Result

- An error message is displayed when opening the nonexistent address.
- The working website opens after the address is corrected.

---

## Opening a nonexistent page on a website

### Preconditions

- A link to a page for which the website returns a 404 error is available.

### Steps

1. Open the link to the nonexistent page.
2. Open a working page on the same website.

### Expected Result

- The website's response for the nonexistent page is displayed rather than an offline error message.
- The working page opens.

---

## Using another tab when a page fails to load

### Steps

1. Open a working website.
2. Open a new tab and enter a nonexistent address, for example, `https://example.invalid`.
3. Wait for the error message.
4. Return to the first tab and follow a link to another page.

### Expected Result

- The error in the second tab does not interfere with the first tab.

---

## Opening a website with an invalid certificate

### Preconditions

- An HTTPS website with an invalid certificate is available.
- Example websites: [Test Data](../test_data.md#http-and-network-errors).

### Steps

1. Open a working HTTPS website.
2. In the same tab, open a website with an invalid certificate.
3. Return to the previous page without proceeding past the warning.

### Expected Result

- A warning is displayed when opening the website with an invalid certificate.
- The website content does not open in place of the warning.
- The previous page opens when navigating back.

---

## Using another tab during a certificate error

### Preconditions

- An HTTPS website with an invalid certificate is available.

### Steps

1. Open a website with an invalid certificate.
2. Without proceeding past the warning, open a new tab and navigate to a working HTTPS website.
3. Return to the first tab.

### Expected Result

- The working HTTPS website opens in the new tab.
- The certificate warning remains in the first tab.

---

## Opening pages after disconnecting from a VPN

### Preconditions

- A VPN is configured, and connections without the VPN are allowed.

### Steps

1. Connect to the VPN.
2. Open a website in Vanadium.
3. Disconnect from the VPN.
4. Return to Vanadium and navigate to a page on the website that has not been opened before.

### Expected Result

- The new page opens after disconnecting from the VPN if an internet connection is available.
