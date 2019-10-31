The Rootstrap Styles module provides a few action hooks that can be used in your theme/plugin code to add styles in the Customize Preview and on the front end.

## Add inline styles to registered stylesheet

This action makes the Styles object available for adding styles. 

**hook:** "rootstrap/styles/{$handle}" where $handle is the corresponding stylesheet handle passed into Rootstrap\Styles\Manager.

For example:

```
add_action("rootstrap/styles/my-theme-styles-handle", function($styles){

    // Add a custom property
    $styles->customProperty([
        'name'  => 'my-custom-property-name', // The CSS custom property - eg var(--my-custom-property-name)
        'value' => theme_mod( 'my-related-setting' ), // The value to assign to the custom property
    ]);

    // Add CSS styles
    $styles->add([
        'selector' => '.my-selector', // The CSS selector
        'styles'   => [
            'color' => theme_mod( 'my-color-setting' ) // The CSS property and value 
        ],
        'screen'   => 'tablet-and-up' // the corresponding media query, if set
    ]);
});
```

## Refresh styles when changes are made in the Customizer

This hook will refresh the associated stylesheet's inline styles in the Customize Preview when changes are made in the Customizer controls. Just add any controls you wish to trigger a styles refresh to the array available in the filter. No need to control the Customize Preview styles with additional javascript!!!

**hook:** "rootstrap/styles/{$handle}/previewRefresh" where $handle is the corresponding stylesheet handle passed into Rootstrap\Styles\Manager.

For example:

```
add_filter("rootstrap/styles/my-theme-styles-handle/previewRefresh", function($controls){

    $controls[] = "my-customizer-control";
    $controls[] = "my-customizer-color-control";

    return $controls;
});
```
