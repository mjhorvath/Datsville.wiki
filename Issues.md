Further development of Datsville has stalled somewhat mainly due to the size of the model and the issues this causes with editing and rendering software.

1. Datsville's file size is large.
	1. POV-Ray requires at least 16 GiB of RAM to process and render the model currently.
	2. LDView requires several minutes to fully load Datsville into memory even on a modern computer.
2. Datsville's physical dimensions are large.
	1. In LDView the camera movement controls become less responsive when the camera distances are huge.
	2. LDCad draws coincident surfaces at large camera distances.
	3. LeoCAD's camera draw distance is too small for Datsville. Large parts of the model get clipped and are invisible.
	4. MLCad's camera controls are wonky in the isometric view. This becomes an issue with large models.
3. Datsville is made of many, many polygons.
	1. In LDView I get framerates in the single digits when viewing Datsville. Sometimes less than 1 FPS.
	2. I've tried converting Datsville to OBJ and loading it in Blender. The program simply crashes.

Additionally:

4. MLCad does not support nested MPD files. It will throw an error and complain each time it encounters one. (Leading to potentially dozens of dialog windows that you have to click through.)
5. Program #1 may have features A, B and C. Program #2 may have features D and E. Program #3 may have features F and G. It's very frustrating juggling all these different programs. For a large project this is *a lot* of extra busy work.

Fortunately, Datsville is built in sections and layers, so you can edit different portions of the model separately. But editing and viewing the model as a whole is still very difficult.