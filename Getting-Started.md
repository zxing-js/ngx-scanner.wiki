## Installation

To install this package, run:

```bash
yarn add @zxing/ngx-scanner@latest
```

or

```bash
npm i @zxing/ngx-scanner@latest --save
```

Then import it into your Angular `Module`, see [Usage](#usage).


### Installation Problems

If you experience problems upon installing the component, please run
```bash
npm install --global --production windows-build-tools
```
and try again. If the problem still occurs, file an [issue](/zxing-js/ngx-scanner/issues/new).

## Usage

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