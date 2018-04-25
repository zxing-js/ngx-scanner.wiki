In your CSS, define an extra class and pass it to the component with the `cssClass`-parameter. CSS might look like this:

```css
/deep/ .small-video {
    max-height: 70vh;
    width: 100vw;
    object-fit: contain;
}
```

Due to view-encapsulation it is required that the CSS-class that is to be used can be 'seen' from inside the scanner-component. 
In the example this is achieved with the `/deep/` keyword. 
Since this is not the best way to achieve the desired behavior and `/deep/` is deprecated by Angular, 
the attribute will be removed in the next major version of the component (2.x) and replaced by an `ngTemplate` solution.