Import it on your module file:

```typescript
// some.module.ts
import { NgModule } from '@angular/core';

// your very important imports here

// the scanner!
import { ZXingScannerModule } from '@zxing/ngx-scanner';

// your other nice stuff

@NgModule({
  imports: [ 
    // ...
    // gets the scanner ready!
    ZXingScannerModule,
    // ...
  ]
})
export class SomeModule {}
```

Put the component in the interface:

```html
<!-- some.component.html -->
<zxing-scanner></zxing-scanner>
```

And that's it! 😉