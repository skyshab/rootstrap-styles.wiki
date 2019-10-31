Bind the Rootstrap Styles Manager within a Hybrid\Tools\ServiceProvider class. 

Example Provider:

```
<?php
use Hybrid\Tools\ServiceProvider;
use Rootstrap\Rootstrap;
use Rootstrap\Devices\Manager as RootstrapDevices;
use Rootstrap\Screens\Manager as RootstrapScreens;
use Rootstrap\Styles\Manager  as RootstrapStyles;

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
        $this->app->singleton( 'rootstrap', 
            new Rootstrap() 
        );
 
        /**
         * Devices Manager
         */
        $this->app->singleton( 'rootstrap/devices',
            new RootstrapDevices()
        );  
 
        /**
         * Screens Manager
         */
        $this->app->singleton( 'rootstrap/screens',
            new RootstrapScreens(
                // Devices collection
                $this->app->resolve('rootstrap/devices')->collection()
            )
        );    

        /**
         * Styles Manager
         */
        $this->app->singleton( 'rootstrap/styles',
            new RootstrapStyles(
                // Stylesheet handle
                'my-theme-styles-handle',
                // Screens Collection
                $this->app->resolve('rootstrap/screens')->collection()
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
2) A Screens Collection to use for the styles.
 



