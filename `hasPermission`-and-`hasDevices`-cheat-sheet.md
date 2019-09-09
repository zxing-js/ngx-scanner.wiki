# Cheat Sheet 💩

## How it works?

```typescript
let scanner = new ZXingScannerComponent();
```

### [`scanner.hasPermission`][0] check

[![zxing-js 2fngx-scanner 1](https://user-images.githubusercontent.com/3942006/41470107-f61bd7f4-7085-11e8-94a7-b7446ce58cb3.png)](https://docs.google.com/drawings/d/1hbgMyl0AbaCtsdsy_BW6EizarFetNGn-WHh0woQbWyg/edit?usp=sharing)

### [`scanner.hasDevices`][1] over check

[![zxing-js 2fngx-scanner enumeratedevices](https://user-images.githubusercontent.com/3942006/41470416-e08d6d84-7086-11e8-970c-5e0231a12208.png)](https://docs.google.com/drawings/d/1L8MzOYxHmShGp6mZY1pd70xr68Jmxa-lmPLFtlRaIUM/edit?usp=sharing)

## State meanings

> Below we have something I call `qubool` (quantum `bool`eans), because they're booleans with multiple values, more than 0 and 1, like a `qubit`.

### [`scanner.hasPermission`][0]

| State       | 😎   | Description
| :---------: | :--: | :--
| `true`      | ✔     | Permission Granted.
| `false`     | ❌    | Permission Denied.
| `undefined` | ❔    | Not checked yet.
| `null`      | ⭕    | Check has failed and the state couldn't be updated.

### [`scanner.hasDevices`][1]

| State       | 😎   | Description
| :---------: | :--: | :--
| `true`      | ✔     | Usable devices found. 
| `false`     | ❌    | No available devices.
| `undefined` | ❔    | Not checked yet.
| `null`      | ⭕    | Check has failed and the state couldn't be updated.

[0]: https://github.com/zxing-js/ngx-scanner/blob/c08b0576b084dc4a5a179e0bfdd20b0edc493191/src/app/modules/zxing-scanner/zxing-scanner.component.ts#L65
[1]: https://github.com/zxing-js/ngx-scanner/blob/c08b0576b084dc4a5a179e0bfdd20b0edc493191/src/app/modules/zxing-scanner/zxing-scanner.component.ts#L164