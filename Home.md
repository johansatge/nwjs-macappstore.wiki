# Publishing NW.js apps on the Mac App Store: a detailed guide

## Requirements

@todo xcode, app dev account...

*This guide assumes you have an active developer account. If this is not the case, you can visit the [Apple Developer Program](https://developer.apple.com/programs/) page, and click on Enroll. Applying costs $100 per year.*



## Important informations

Please be aware that **NW.js** currently does not officially supports publishing on the Mac App Store.

NW.js is based on Chromium, which uses *private APIs* ([what is a private API](http://stackoverflow.com/questions/3000681/what-are-private-apis)), that are not allowed on the MAS.

So to comply with the MAS rules, you will need to use a patched, custom binary in which those APIs are no longer used.

This binary has been tested and is used to run several applications on the MAS, but keep in mind that you may come across unexpected issues.

If you want more informations, or compile the binary by yourself, you can check [this document](COMPILING.md).
