> This wiki page will be updated with better documentation. The below is meant to serve as an example of how to add styles to your badges.

To change the colour of FontAwesome Icons, add the following to `extra.less`:
```
.colorBadgeRed {
    @badge-color: red;
    .badgeIcon.badgeIcon--fa {
        color: @badge-color !important;
    }
    a & {
        color: @badge-color !important;
      }
}
```
Change the class name `colorBadgeRed` to anything that suits you; Add any relevant styling to the class for recursive use. We are directly targeting `badgeIcon` so your styling will be limited to just the badges icon. IF you want to style the text or any additional components, you will need to target their classes directly.

You will need to reference `colorBadgeRed` on the `CSS Class` when you edit or create your badge for your styling to take effect.

> To be updated with full class documentation later.