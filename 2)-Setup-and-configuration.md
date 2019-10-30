Bind the Rootstrap Styles Manager within a Hybrid\Tools\ServiceProvider class. 

Example Provider:

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;
use Rootstrap\Devices\Devices as RootstrapDevices;
use Rootstrap\Devices\Manager as RootstrapDevicesManager;
use Rootstrap\Screens\Screens as RootstrapScreens;
use Rootstrap\Screens\Manager as RootstrapScreensManager;
use Rootstrap\Styles\Styles   as RootstrapStyles;
use Rootstrap\Styles\Manager  as RootstrapStylesManager;

/**
 * Rootstrap service provider.
 *
 * @since  1.0.0
 * @access public
 */
class RootstrapProvider extends ServiceProvider {

    /**
     * Register classes and bind to the container
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function register() {

        /**
         * Rootstrap Core
         */
        $this->app->singleton( 'rootstrap', Rootstrap::class );

        /**
         * Devices Manager
         */
        $this->app->singleton( 'rootstrap/devices',
            new RootstrapDevicesManager(
                // devices instance
                new RootstrapDevices()
            )
        );  
 
        /**
         * Screens Manager
         */
        $this->app->singleton( 'rootstrap/screens',
            new RootstrapScreensManager(
                // Screens instance
                new RootstrapScreens(),
                // Devices collection
                $this->app->resolve('rootstrap/devices')->collection()
            )
        );    

        /**
         * Rootstrap Styles Manager
         */
        $this->app->singleton( 'rootstrap/styles',
            new RootstrapStylesManager(
                // Stylesheet handle
                'my-theme-styles-handle',
                // Styles instance
                new RootstrapStyles(
                    // Screens Collection
                    $this->app->resolve('rootstrap/screens')->collection()
                )
            )
        ); 
    }

    /**
     * Boot Modules
     *
     * @since  1.0.0
     * @access public
     * @return void
     */
    public function boot() {
        $this->app->resolve('rootstrap')->boot();
        $this->app->resolve('rootstrap/devices')->boot();
        $this->app->resolve('rootstrap/screens')->boot();
        $this->app->resolve('rootstrap/styles')->boot();         
    }
}

```

The Rootstrap\Styles\Manager class accepts two arguments upon instantiation:

1) The handle for the stylesheet that inline styles will be added to. 
2) A Styles Collection to add the styles to. 

The Rootstrap\Styles class accepts a Collection of Screens upon instantiation. This Collection defines the responsive breakpoints used when adding styles. 



