Some tips and tricks for advanced users.

## Home screen button

On Android, iOS and Windows it is possible to add a Reacticz icon to your home screen. When launched from it, Reacticz will appear fullscreen (ie without url bar or browser buttons) - looking pretty much like a native app.

See [this guide](http://www.howtogeek.com/196087/how-to-add-websites-to-the-home-screen-on-any-smartphone-or-tablet/) for platform-specific guidance on how to create home screen shortcuts.

## Multiple dashboards on the same device

Running out of screen space? Want to have separate dashboards for separate rooms or occasions?

You can actually create more than one Reacticz dashboard on a given device/browser. Since v0.1.10, when unlocking your dahsboard, a bar shows up at the bottom of the screen. Click the + button to add a new blank dashboard. You can then use the arrows to switch between your dashboards.

Server settings are shared between all dashboards, but the device selection and layout will be specific to each. When sharing your configuration from the About page, you can choose to also share the layout of your current dashboard. Only one dashboard can be shared at a time. 

**Note for iOS users**: on Android, adding an alternative dashboard to your home screen will work as expected. However on iOS, this operation creates a sandboxed version of the page every time, meaning that a new blank Reacticz dasboard will be created every time. You can use the URL-based config sharing options from the About page to copy your settings to the new sandboxed app.

**Note if you were using the experimental multi-dashboard of 0.1.9:** The data model has changed in 0.1.10 but it should migrate automatically when you upgrade. Note that the original ids of your dashboards might change in the process (eg the first dashboard was ?1 and is now ?0).