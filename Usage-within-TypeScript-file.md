Once the package is imported, you can use it in your Angular application:

```html
<zxing-scanner #scanner></zxing-scanner>
```

```javascript
import { ViewChild } from '@angular/core';

export class AppComponent {

   @ViewChild('scanner')
   scanner: ZxingScannerComponent;

   doSomething(): void {
      this.scanner.device = this.getBackCamera();
   }

}
```