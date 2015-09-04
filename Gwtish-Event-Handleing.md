The GWTish event handleing system allows clicks and other mouse events to easily be detected on the widgets.
An example of how to add a click handler is given below;


		Label clickExample = new Label("This could be any widget type");
		clickExample.addClickHandler(new ClickHandler() {			
			@Override
			public void onClick() {
				//Do something when clicked on
			}
		});

The Label would then be interactable provided a few conditions are met;

1. The Label is added to the scene and has not been hidden with the built in hide/show functions (clickExample.hide())
2. The ModelManagment.getHitables(ray,true,currentTouchState); function is being fired each frame.

The ray variable must be the ray cast from the mouse into the scene.
Then currentTouchState is a enum that represents the current mouse or touch action.

It is upto the implementation to supply the correct enum per click/touch.


Notes;

Its acknowledged that the ModelManagment.getHitables(..) is not yet very intuative. In future at least part of the touch state handling might be moved internally.

