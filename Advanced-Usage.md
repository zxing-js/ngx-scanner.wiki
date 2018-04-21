You can use some very cool attributes if you want:

```html
<zxing-scanner
    [scannerActive]="scannerActive"
    [device]="selectedDevice"
    [cssClass]="'small-video'"
    (camerasFound)="displayCameras($event)"
    (scanSuccess)="handleQrCodeResult($event)"
></zxing-scanner>
```


Also, you can reference the component from the template and do awesome things in the script side:

```typescript
// <zxing-scanner #scanner></zxing-scanner>

import { ViewChild } from '@angular/core';

export class AppComponent {

   @ViewChild('scanner')
   scanner: ZxingScannerComponent;

   doSomething(): void {
      this.scanner.device = this.getBackCamera();
   }

}
```