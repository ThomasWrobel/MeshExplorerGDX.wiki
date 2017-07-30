As part of making the MeshExplorer game,I am also making a set of classes for the creation of fully 3D interfaces.
The API of the classes will be (vaguely) based on GWT, with "Widgets" reflecting similar functions.

A Widget is a interface element, all widgets are ModelInstances and all widgets can be composed in other widgets designed for composition.  Each widget is a 2d plane, with each one being able to be positioned individually in 3D space. 

Examples of the Label, HorizontalPanel and VerticalPanel widgets are below:

##Label

public Label (String contents)

public Label (String contents,float MaxWidth)


![labelexamples](https://cloud.githubusercontent.com/assets/5695185/9686631/2a11bf50-5325-11e5-8890-f7e9d0835f2d.png)

The Label class lets you quickly display text in 3D space. Like all GWTish Widgets it extends a ModelInstance, so it is easy to create and place on your scene in just a few lines:

	Label exampleLabel = new Label("I'm a label!");
	exampleLabel.setToPosition(new Vector3(1000f,0f,0f));

        //(then just add it to the list of renderables to be rendered each frame. 
        //ModelManagment is a class that  does this)
	ModelManagment.addmodel(exampleLabel);

Labels auto-size to fit the text you give them, and text can be changed at any time. 

        exampleLabel.setText("new text");

Text is rendered and controlled using [Valves Distance Field Shader](http://www.valvesoftware.com/publications/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf) technique. This lets it look good very close without needing ultra-large resolutions.
The shader also allows various effects such as outline, shadow and glow.
These can be set via a style setting:

		exampleLabel.getStyle().setColor(brightGreen);
		exampleLabel.getStyle().setTextGlowColor(brightGreen);
		exampleLabel.getStyle().setTextGlowSize(1.2f);

This style object is merely providing handy shortcuts to change the shader attributes, which can still be set manually if you want to.

NOTES:

Like all GWTish widgets, things are still subject to change, and the code is VERY messy.
Note in the images the label is cropped right to the edge of the text - making glows and outlines look odd. Padding will let the text not rest exactly on the edge, thus allowing room for effects.
Additionally, text regeneration redraws the whole bitmap image internally. In future it should be optimized to only alter text that has changed. This will allow "live typing" style effects to be done with less overhead.


## Horizontal and Vertical Panels
public HorizontalPanel()

![horizontalandverticalpanelexamples](https://cloud.githubusercontent.com/assets/5695185/9686630/2a07390e-5325-11e5-8974-eb44505dd359.png)

The Horizontal and Vertical panel classes are an easy way to compose Widgets together.

                HorizontalPanel hpExample = new HorizontalPanel();
		Label one   = new Label("|one|");
		Label two   = new Label("|2|");
		Image three = new Image(Gdx.files.internal("data/normalmaptests/bricks_handpainted_col.png")); 
		Label four  = new Label("|four|");
				
		hpExample.add(one,two,three,four);


This example is the top row in the image. This is how you would place three labels and an image in a horizontal line. (An Image is another Widget class, not covered here yet, but is very simple to construct as you can see above). 

Once a widget is added to a Horizontal or Vertical Panel with "add", it is attached - meaning it will move and rotate as if pinned to the panel if the panel moves or rotates.
If a widget inside the panel changes size (such as a label getting more text added to it), all other widgets are automatically repositioned to make room for it.
In this manner it behaves much like a GWT HorizontalPanel.

As all panels are themselves widgets, they can be placed into other panels, allowing composite widgets to be made easily. (see second example in the image above).

                VerticalPanel vpExample  = new VerticalPanel();
		Label one   = new Label("(1)");
		Label two   = new Label("(2)");
		
		HorizontalPanel threeSubPanel = new HorizontalPanel();
		Label sub1   = new Label("|3a|");
		Label sub2   = new Label("|3b|");		
		Label sub3   = new Label("|3c|");				
		threeSubPanel.add(sub1,sub2,sub3); //put 3 labels in a horizontal panel widget
		
		Label four  = new Label("(4)");
		
		vpExample.add(one,two,threeSubPanel,four); //add all 4 widgets we made above to the vertical panel

		vpExample.setCellHorizontalAlignment(one,   HorizontalAlignment.Left); //set the alignment of the first two widgets
		vpExample.setCellHorizontalAlignment(two, HorizontalAlignment.Right);



The above example places two labels, a horizontal panel, and another label into a vertical panel.
The horizontal panel itself contains three labels.

As you can see the result is the structure you would expect, with the size of both vertical and horizontal panels being enough to just cover the size of their contents.

Additionally the "setCellHorizontalAlignment(..)" allows us to set the alignment of any widget in a panel.

NOTES:
- In the image, You will see the panel's outline overlaps with the widgets a bit. This is partly due to a lack of padding, but also due to the fact the widgets are raised up a bit above the panel. This is due to render-order issues that are being worked on. (Widgets placed exactly overlapping will confuse the render system as to what background should appear)

- the panels have shader control for their background and border styles. (Not covered yet here, but controlled much like the text style)

**Notes (July 2017):**

**This project has been split of into a separate one called GWTish.**
**Its been vastly updated with fixs and functionality, so the doc above is a bit outdated. 
Of particular note is a zindex style ordering allowing widgets to be close together, more text style options, and even css-like animations **
