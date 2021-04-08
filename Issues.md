Further development of Datsville has stalled due to the size of the model and a variety of issues with editing and rendering software:

1. Datsville's file size is large.
	1. POV-Ray requires at least 16 GiB of RAM to process and render the model currently.
	1. LDView requires several minutes to fully load Datsville into memory even on a modern computer.
1. Datsville's physical dimensions are large.
	1. In LDView the camera movement controls become less responsive when the camera distances are huge.
	1. LDCad draws coincident surfaces at large camera distances.
	1. LeoCAD's camera draw distance is too small for Datsville. Large parts of the model get clipped and are invisible.
	1. MLCad's camera controls are wonky in the isometric view. This becomes an issue with large models.
1. Datsville is made of many, many polygons.
	1. In LDView I get framerates in the single digits when viewing Datsville. Sometimes less than 1 FPS.

Additionally:

1. MLCad does not support nested MPD files. It will throw an error and complain each time it encounters one. (Leading to potentially dozens of dialog windows that you have to click through.)

Fortunately, Datsville is built in sections and layers, so you can edit different portions of the model separately. But editing and viewing the model as a whole is still very difficult.