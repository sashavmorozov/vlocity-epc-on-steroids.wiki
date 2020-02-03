This is a little summary on making screenshots for EoS.

### On mac
1. Use [Skitch app](https://apps.apple.com/gb/app/skitch-snap-mark-up-share/id425955336?mt=12) (free)

### On win
1. Use a build-in app (Win+S)

### Image proportions
1. Aim for 16:9 (preferably) or 4:3 screenshot size ratio
2. If the screenshotted are wider than 1024px:
    * Aim for 1920 x 1080
    * This corresponds to full HD screen or a quarter of UHD screen

3. If the screenshotted are not wider than 1024px (or 512px?): 
    * Use your best judgment
    * Ideally to avoid image scaling when showing an article to a user


### Content Management
1. All content should be stored in a dedicated repository https://github.com/sashavmorozov/github-content

### Content Placement
1. An image should have a width set to 512px, if it is wider than 512px
2. An image should use actual width, if it is not wider than 512px
3. Use the `<kbd>` tag to wrap images into a container with a border
```
<kbd><img src="https://github.com/sashavmorozov/github-content/blob/master/vlocity-epc-on-steroids/installation-instructions/download-assets/step_1.png?raw=true" width="512"></kbd>
```