## Project

1. Get licensing permission from all of the original model creators. (CC BY-NC-SA is preferred, but public domain is okay too.) 
1. Determine if any additional model/sub-model organizational steps are needed. 
1. Create a collection of helper scripts to make it easy to generate renderings, animations, panoramas and so forth using POV-Ray and/or other modeling/rendering packages. 
1. Streamline the model submission process so that new content can be added quickly and easily. 
1. Create one or more virtual Web tours, a role-playing game, or an interactive map. [I started created an interactive town map in HTML and a CRPG in RPG Maker]


## Models

1. Moving vehicles should contain drivers. [ongoing]
1. Building models should include interior details such as beds, appliances, stairs, etc. wherever possible. [ongoing]
1. Models should not contain part primitives. Part primitives should be replaced with official parts when they become available, or copied into a new file or sub-model of an MPD file. [ongoing]
1. Building, vehicle and minifigure models should be centered and sitting upon the origin. Use "axis_32s.dat" too help orient models. [ongoing]
1. Strip all vehicles and pedestrians from the building models and add them to the traffic layer. [ongoing]
1. Traffic layer needs to be gone over again to make sure cars and pedestrians are standing correctly on the ground, sitting on the grass, etc. [ongoing]
1. Update myboxer's "box_list.ini" if possible. [ongoing]
1. Yards need bushes, gardens, flowers, fences, etc. [ongoing]
1. There need to be more minifigures walking around or inside buildings. There need to be more minifigs and vehicles in general. [ongoing]
1. All minifigures and vehicles should be unique and none should be used more than once. [ongoing]
1. Make the minifigure population more diverse in gender and race. [ongoing]
1. Driveways need to be aligned with the tile grid. [ongoing]
1. Make sure trees are positioned properly on the studs underneath them. [ongoing]
1. Make sure pedestrians aren't walking into light poles and the like. [ongoing]
1. Lower buildings with ground tiles so the ground is flush with the grass. [ongoing]
1. Add missing titles/descriptions to all sub-models in MPD files. [ongoing]
1. Check the gridded ground layer for misaligned building models. [ongoing]
1. Fire hydrants, trash cans and bus stops need to be placed individually instead of in groups in case they are blocking driveways or doorways. [ongoing]
1. <s>Create driveways that slope smoothly into the roads. See Mike Gallagher's examples.</s> [But how do I build driveways if the road section lies at an incline?]
1. Need to figure out the best way to implement sloped roads, curved roads, and heightfield terrain.
1. Design some nice looking terrain.
1. Make sure streetlamps can be ratcheted to the correct orientation when placed on inclined slopes. [only applies to inclined roads, which there aren't any of yet, except for the ones in the "studies" folder]
1. "building_058_bundenogkanden.mpd" has a lower storey that is being clipped by the ground.
1. <s>Replace petrol station's baseplates with SNOT roads.</s>
1. <s>The cell tower looks more like a tornado siren. Repurpose and rename?</s>
1. Make sure all "boxed" parts have edge lines. It's possible Tore Eriksson's boxed parts all had edge lines, and that I overrode them with my own edge line-less parts mistakenly.
1. <s>Baseball players are missing from the baseball field.</s>
1. <s>The grocery store needs some parking spaces.</s>
1. <s>Not sure what "t04i1304.dat" and "t04o1304.dat" are for. Can they be safely deleted?</s>
1. <s>Why are "dx900.dat" and "dx901.dat" needed? Also "camera.dat" and "look_at.dat".</s>
1. Datsville has a FM radio tower, but no FM radio station. [could repurpose the telephone exchange for this]
1. <s>The city needs fire hydrants.</s>
1. <s>There are still some TLG-designed or inspired models that (unfortunately) need to be removed.</s>
1. <s>I am thinking about changing the asphalt color from black to dark gray, and the sidewalk color from white to light gray. Those colors would look a little more urban or more realistic. But I'm not sure an urban look is really desirable. Note also that the earliest designs for Datsville featured black roads with white sidewalks.</s>
1. I would like to add a model of a very giant tree somewhere.
1. Baseball field needs spotlights and a fence surrounding the outfield. [fence is done]
1. <s>One-way streets need two traffic signals facing the same direction at intersections since both lanes are going in the same direction.</s>
1. <s>A lot of sub-models are "inlined", which is a bad thing as they are better left as MPDs. Need to obtain the original models or reverse this inlining if possible.</s> [caveat: MLCAD doesn't like nested MPDs.]
1. <s>The streets layer is a major PITA to edit because it has so many parts. Need to split it into square "cells".</s>
1. <s>I'm not real happy with block #8 where the university once stood. It needs to be made more parklike.</s>
1. <s>There may be too many streetlights in Datsville. I should at least try to use single-bulb lamps instead of double.</s> [I have switched to using single bulb lamps]
1. <s>Train tracks should be bumped up a little more in height.</s>
1. I'm not real happy with how the city depot and airport turned out. They seem crude and boring, except for the airport runway which turned out nice.
1. <s>Streets should be broken down into smaller modular sections to make it possible to add crosswalks, road markers, and other road paint. will need to be done when implementing driveways anyway.</s>
1. <s>Maybe make two railroad lines for the whole length through the city. Attach a train station to both lines.</s>
1. The airport is too close to the city. Move it farther away and build a road leading up to it.
1. Maybe create a new model category "furniture" to make the creation and sharing of building interiors easier. [started, but needs to be expanded]
1. <s>Remove email addresses from models entirely and rely on contact list alone for contact info.</s>
1. <s>Make sure all model and sub-model filenames are lowercase since the file system may be case-sensitive.</s>
1. <s>Several models still have inlined sub-models that need to be turned back into proper LDR sub-models.</s>
1. <s>Each model and sub-model needs to have the proper software license attached to it.</s> [sub-models not done yet]
1. <s>The tag 'Unofficial Model' needs to be replaced with 'Unofficial Datsville Model' in each model and sub-model.</s>
1. Some artist tags in models and sub-models remain blank and should be filled. [sub-models not done yet]
1. Buildings with open backs should be closed, IMO. But I also don't want to deviate from the original creator's vision. Dilemma.
1. Add light sources to all models for night-time renders. [but this will increase render time x1000]
1. <s>Adjust the scene so that y = 0 is at the grass/sidewalk surface instead of the road surface.</s>
1. <s>The town hall uses illegal baseplate placement for floors.</s> [still need to build new replacement floors, however]
1. <s>Make the bridges 8 studs wider.</s>
1. <s>Bike paths need to be moved a little to align with the tile grid.</s>
1. <s>Fire hydrants, trash cans and bus stops need to be aligned with the tile grid.</s>
1. <s>Move fire hydrants etc. to overlayer.</s>
1. <s>Move street signs to overlayer.</s>
1. <s>Copy Buddhist shrine trees to a new type of tree.</s>
1. <s>Runway needs blinky lights.</s>
1. <s>Airport runway is too narrow.</s>
1. <s>Railroad crossing hardware needs to be moved to the top layer.</s>
1. <s>"building_007_firecompany" has people in it that need to be moved to the traffic layer.</s>
1. <s>"building_086_redwarehouse" has people in it that need to be moved to the traffic layer.</s>
1. <s>"building_080_garagexsmall" has people in it that need to be moved to the traffic layer.</s>
1. <s>"building_020_baitshop" has people in it that need to be moved to the traffic layer.</s>
1. <s>"building_075_buddhisttemple" has people in it that need to be moved to the traffic layer.</s>
1. <s>"building_040_lookouttower" has people in it that need to be moved to the traffic layer.</s>
1. <s>Block 6 base needs to be edited so that building 21 can be lowered by 8 LDU.</s>
1. <s>High school needs to be split into top and bottom layers.</s>
1. <s>Supermarket needs to be realigned with the ground grid.</s>
1. <s>Radio tower is sitting on a green block instead of concrete.</s>
1. "building_030_policehq.mpd" has people in it that need to be moved to the traffic layer. [tricky]
1. "building_017_nationalbank.ldr" has people in it that need to be moved to the traffic layer. [tricky]
1. "building_031_carriagehouse.mpd" has people in it that need to be moved to the traffic layer. [tricky]
1. "building_002_townhall.mpd" has a person in it that needs to be moved to the traffic layer. [tricky]
1. <s>"building_002_townhall.mpd" intersects sidewalks, street lamps and trashcans because it is too wide.</s>
1. "vehicle_054_monaro.mpd" has a person standing outside the car that needs to be moved to the traffic layer.
1. <s>Arrow road construction signs need to be moved to the streets overlayer.</s>
1. <s>Shopping center and pizza place parking lots should be converted to SNOT like the other roads.</s>
1. <s>Shopping center should be raised by 8 LDU.</s>
1. Maybe replace "building_024_andershouse.ldr" since it is out-of-scale. But you could argue buildings like the post office are out-of-scale too.
1. <s>Or, scale "building_024_andershouse.ldr" up to its correct size/scale.</s> [decided not to]
1. The model "building_024_andershouse.ldr" is missing a few bricks.
1. <s>Replace one of the two identical bridges with another bridge model.</s>
1. <s>Rocky baseplates need to be thickened by 8 LDU so they are the same height as the areas surrounding them.</s>
1. Rocky baseplates should be replaced with regular bricks. I want to steer away from using any contoured baseplates at all if possible.
1. <s>Office building should have solar panels instead of gardens on top.</s>
1. The train looks like it's electrically powered. Need power lines for the train.
1. Curved road tiles should maybe have a narrower sidewalk that follows the shape of the curve, and leaves the rest as grass.
1. <s>Should maybe create custom SNOT sidewalks for the area around the Town Hall since the building is so large.</s> [no longer necessary]
1. <s>Name the streets and add the names to the traffic lights and street signs.</s>
1. Airplane hangar needs a roof. I saw photos of the physical model the LDraw model is based upon, and it had a roof on it.
1. High school needs classrooms, teachers and students.
1. <s>High school needs a parking lot.</s>
1. Need a farm across the river. [corn crops have been planted, still need a farm house]
1. <s>Shopping center is maybe too wide, requiring modifications to the adjacent SNOT roads.</s> [this is no longer true]
1. Airport is maybe too long. Ideally you should be able to wind a road around the outside of it.
1. Need to map out and plan the actual bus routes, then update the positions of the bus stops accordingly.
1. Need a bus depot.
1. Phase out European-style road signs in favor of custom non-TLG American-style road signs (or vice versa).
1. <s>Maybe there is a compromise between the current wide streets and sidewalks and Datsville's earlier narrow streets and sidewalks. For instance, the sidewalk widths could be reduced to a width of 4 studs. Maybe. This would require reorienting all the buildings and adding strips of grass to fill the new space. It would also leave weird "hooks" at some intersections, such as where a street meets a parking lot.</s>
1. <s>I kind of think the larger version of the habidome looks better than the small one.</s> [changed my mind]
1. Some of the longer parking lots need arrows painted on them to indicate which direction to enter and exit. [partially completed]
1. <s>The slopes used in railroad crossings are not wide enough to fully cover the SNOT roads. Maybe I can use large tiles attached to hinges instead? 6x6 seems to be the largest tile part.</s>
1. Once more people start submitting more residential buildings, maybe move the mining facility outside of town, and put the new residential buildings in the location it currently occupies.
1. Need power lines and utility poles. Need to figure out a realistic route that the power lines should follow.
1. <s>Shopping center may need to be rotated 180 degrees.</s>
1. <s>Road by shopping center has a few missing bricks.</s>
1. <s>Buddhist shrine should be lowered 1 plate.</s> [Added some rounded plates below the statues instead.]
1. <s>Guards and priest at Buddhist shrine are misaligned.</s>
1. <s>Foul line posts on baseball field should be exactly in line with white foul lines.</s>
1. <s>Bike path may be misaligned. Need to double-check. The rest stop in the renaissance park is off by a bit compared to the path too.</s>
1. Clear some space in the corn field from around the buffalo. Maybe create a meandering path of trampled corn leading up to it.
1. Grass should maybe be 1 plate higher than sidewalks.
1. Radio tower needs cables/lines and maybe some dishes.
1. <s>Bicyclist needs to be moved over 1/2 a stud.</s>
1. <s>The bait shop may not be aligned correctly with the surrounding terrain. Need to double check.</s>
1. <s>The sidewalks and driveways use a light bluish gray color, whereas most buildings just use a light gray color. These two colors don't match very well.</s>
1. There need to be more fire hydrants.
1. <s>Should put traffic into zones, just like streets.</s>
1. <s>Some of the baseball players are clipping into the ground.</s>
1. Traffic lights, street lights, street signs, trash cans and fire hydrants should maybe all be colinear. This means traffic lights move inward 1/2 stud. Fire hydrants, trash cans and street lights move outward 1 stud. Street signs look okay. [or maybe not]
1. <s>One of the white police vans is missing some bricks on its side.</s>
1. <s>Add another umpire next to first base on the baseball field.</s>
1. <s>Animal exhibit uses some illegal construction techniques. It is also in a bad location outside of town. Fix the issues, and move it next to the stadium and shrine maybe.</s>
1. <s>Move the Buddhist temple closer to the edges of the lot.</s>
1. <s>Maybe move the habidome across the river near where the animal exhibit is currently.</s>
1. <s>Blue bulldozer should have rocks in shovel.</s>
1. <s>Maybe move Anders's house to where the habidome is now.</s> [decided to leave the building as it is]
1. Would like to repurpose the domed police station as Space Command or something, but I don't have permission of the original creator.
1. Habidome needs a path leading up to it through the corn.
1. <s>Umpire is clipping into the bleachers.</s>
1. <s>Bleachers by baseball field are too long.</s>
1. <s>Stadium needs some paths leading up to the doorways. Maybe a concrete "foundation" too.</s>
1. <s>Dumpster by blue apartments needs to be moved into the last parking space instead of sitting in front of it.</s>
1. Stadium needs some spectators.
1. <s>Lot attached to gas station should use the SNOT road corners instead of the rounded plate.</s>
1. <s>Place an alligator on the sand bar in the middle of the river.</s>
1. <s>Boats may be floating above river surface. Need to double check.</s>
1. Maybe replace curved drive near stadium with an additional parking lot.
1. <s>One of the white painted homes is used twice.</s>
1. <s>Move the belvedere to one of the parks.</s>
1. <s>Replace all "neutral" coloring on vehicles and pedestrians with actual colors.</s> [I deleted some duplicates with passengers in them instead of replacing them]
1. Remove street lamps from around the mining storage facility area.
1. Pedestrian walk light signals don't always match the actual crosswalks.
1. <s>Streets should be painted with solid line where cars are supposed to stop at a traffic light.</s>
1. Want a foot bridge connecting parks on both sides of the river.
1. <s>Need curved rail pieces with track ballast underneath.</s>
1. Want a skateboard park in industrial area.
1. <s>Red fence around airport should be facing inward.</s>
1. <s>Maybe the block/building/sector numbers could be moved to the sub-model files. There would need to be some way of turning them on and off. If they could rotate automatically to face the camera, that would be great too. Would need a way to prevent numbers from overlapping.</s> [this is done in POV-Ray now using arrays]
1. Rail parts use regular light and dark gray instead of bluish light and dark gray.
1. Maybe replace underscores with dashes in model file names.


## SNOT roads

1. All road baseplates should be replaced with SNOT roads or regular plates, with the exception of the pink, teal and brown "guide" baseplates used for orienting the other models. [ongoing]
1. Need to consider again which versions/revisions of Mike Gallagher's SNOT roads to base ours upon. He has created several. Some versions feature blue wheelchair ramps for instance.
1. <s>Add sewer drains to SNOT roads.</s>
1. <s>Replace any road baseplates that still might exist with SNOT roads.</s>
1. Maybe switch to version SP05 of Mike Gallagher's SNOT roads if possible.
1. <s>SNOT roads need technic pins to hold themselves together.</s>
1. <s>Parking lot areas should be SNOT like MG's SNOT roads.</s>
1. Use flat, wide, grassy, tall or short SNOT parking lots? [see the studies folder for examples]
1. Maybe there is some way to have SNOT roads that are 8 LDU below the ground level. Maybe. But that would eliminate the nice yellow edge lines along curbs.
1. The sidewalks in "snotroad_45degree_curve_right.ldr" and "snotroad_45degree_curve_left.ldr" are too wide.
1. <s>Pieces in the new diagonal SNOT road model overlap the regular SNOT road models when joining them.</s>
1. Crosswalks/sidewalks should be made wheelchair accessible. Mike Gallagher has made some SNOT roads that are like this.


## Terrain

1. Write a script to populate a terrain mesh with trees. Unfortunately, this would likely have the effect of killing performance just like the corn fields in the current model state.
1. The "terrain_studder" program only works properly with meshes that are scaled to regular studs and plates, not baseplates. I need to come up with some way to cast a ray at the terrain instead of relying on triangle vertices to figure out whether the terrain is flat.
1. The terrain model is currently scaled vertically in the LDR file. Should regenerate the mesh at the correct scale and leave the scaling in the LDR file at the default level.
1. Can I texture map the terrain?
1. <s>The terrain is currently translated by -2560 units in the Z direction. I should leave the terrain at <0,0,0> and translate all the town objects by +2560 units in the Z direction instead.</s>
1. Create water ripples where the water meets the shoreline. I can probably do this in POV-Ray, then export a bitmap and convert the bitmap to an LDraw model.
1. Populate the terrain with randomly placed trees and shrubs. [can do this all in POV-Ray, then export a list of coordinates]
1. Optional texture showing elevation contour lines.


## POV-Ray

1. Turn on SSLT.
1. Turn on "Final" quality radiosity.
1. <s>Use an area light for the sun.</s>
1. Place lights inside buildings, vehicles, etc.
1. Place lights inside street lamps, traffic lights, etc.
1. <s>Turn on focal blur.</s>
1. <s>Use textures for the sky instead of a solid color.</s> [the texture is automatically generated based on the sun position]
1. Use volumetric clouds.
1. Find a cheap server farm to render the scenes. [I have experimented with Microsoft Azure, but only single virtual machine instances]
1. I have updated the file names to a new revision naming scheme, but the object identifiers inside those files have not been updated as well.


## Other

1. Maybe add a "minimap" showing your position on the interactive town map.
1. <s>Test how well the interactive town map behaves on touchscreen devices.</s> [controls seem to work okay, text is way too small though]
1. Need to write a tool that can split, move and join sub-models of the top layers depending on the sub-models' coordinates.
1. In the model map, use a script to place the text labels based on the models' coordinates. Need to write a tool to generate a list of model coordinates.
1. The tool "model_table_generator.hta" doesn't actually require a GUI. With some tweaking it could be made to run from the command line.
1. Rewrite the WScript tools in Python so that MS Windows is not needed to run them. There may be a speed boost too.
1. Figure out how to determine the revision number from the revision hash, and vice versa.