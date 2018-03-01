Once the package is imported, you can use it in your Angular application:

```html
<zxing-scanner
    [scannerActive]="scannerActive"
    [device]="selectedDevice"
    [cssClass]="'small-video'"
    (camerasFound)="displayCameras($event)"
    (scanSuccess)="handleQrCodeResult($event)"
></zxing-scanner>
```