The root of the drawer tree is a `DrawerAsContentsViewModel` instance with ID `Contents_1`.

`DACVM` instances have a property `GeneratedDrawer` which contains the `DrawerViewModel` which represents the visual container that holds things.

The word "drawer" can cause confusion because it can refer to two distinct visual elements: the button that you click on to expand the drawer, and the container that expands from the button.

We call the button a `DrawerAsContentsView` and the container a `DrawerView`.

The `Drawer` model encompasses both concepts, but only uses the IDs from the `DrawerAsContentsViewModel` instances.

I don't think we need any of the interfaces in the "Interfaces" folder. I made them early on in the project when I had one idea of how to structure everything, but then that idea didn't work well with EF Core.