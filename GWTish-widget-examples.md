As part of making the MeshExplorer game I am also making a set of class's for the creation of fully 3d interfaces.
The API of the classes will be (vaguely) based on GWT, with Widgets reflecting similar functions.

For example;

##Label

public Label (String contents)

public Label (String contents,float MaxWidth)


![labelexamples](https://cloud.githubusercontent.com/assets/5695185/9686631/2a11bf50-5325-11e5-8890-f7e9d0835f2d.png)

The Label class lets you quickly display text in 3D space. Like all GWTish Widgets, it extends a ModelInstance so its easy to create and place on your scene in just a few lines;

	Label exampleLabel = new Label("I'm a label!");
	exampleLabel.setToPosition(new Vector3(1000f,0f,0f));

        //(then just add it to the list of renderables to be rendered each frame. 
        //ModelManagment is a class that  does this)
	ModelManagment.addmodel(exampleLabel);

Labels auto-size to fit the text you give them, and text can be changed at any time. 

        exampleLabel.setText("new text");

Text is rendered and controlled using Valves DistanceField shader technique. This lets it look good very close without needing ultra-large resolutions.
The shader also allows various effects such as outline,shadow and glow.
These can be set via a style setting;

		exampleLabel.getStyle().setColor(brightGreen);
		exampleLabel.getStyle().setTextGlowColor(brightGreen);
		exampleLabel.getStyle().setTextGlowSize(1.2f);

This style object is merely providing handy shortcuts to change the shader attributes, which can still be set manually if you want.

NOTES:

Like all GWTish widgets, things are still subject to change, and the code is VERY messy.
In particular with the label, padding has to be supported still. Note in the images the label is cropped right to the edge of the text - making glows and outlines look odd. Padding will let the text not rest exactly on the edge, thus allowing room for effects.
Additionally, text regeneration redraws the whole bitmap image internally. In future it should be optimized to only alter text that has changed. This will allow "live typing" style effects to be done with less overhead.


## Horizontal and Vertical Panels
public HorizontalPanel()


