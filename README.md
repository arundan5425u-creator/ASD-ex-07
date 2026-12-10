# ASD-ex-07
# AIM:
Design and develop a detailed 3D surface and solid model of a conical transition nozzle component (`212224080007_gsd_2`) in the 3DEXPERIENCE platform using Generative Shape Design (GSD) and Part Design, ensuring smooth surface intersections, clean trim boundaries, and dimensional accuracy.

# DESCRIPTION:
The 3D model was created in the 3DEXPERIENCE platform under `212224080007_gsd_2 A.1` by combining surface modeling tools in the Generative Shape Design workbench with solid modeling features in `PartBody` using the standard reference planes (`xy`, `yz`, and `zx` planes). First, the lower cylindrical base collar and the tapered conical frustum were generated using Revolution and Extrude surface operations around the central vertical axis. Next, a closed biconvex (lens-shaped) profile was sketched on an upper horizontal reference plane and extruded vertically to intersect the conical surface, with an upper curved profile used to trim the top edge. Finally, mutual `Trim` and `Join` operations were applied to remove internal overlapping faces along the curved saddle intersection, and the closed surface shell was converted into a solid inside `PartBody`.

The main aim of this modeling exercise is to demonstrate surface intersection, mutual trimming, and hybrid surface-to-solid workflows in Generative Shape Design within 3DEXPERIENCE. This process helped in understanding how complex curved junctions between conical and extruded surfaces are constructed, trimmed, and solidified cleanly.

# CHALLENGES FACED TO DEVELOP:
While developing the conical nozzle model in Generative Shape Design, selecting the correct elements to keep or remove during mutual `Trim` and `Split` operations between the conical frustum and the upper curved walls required careful attention. Ensuring that the intersecting surfaces completely crossed one another without leaving micro-gaps along the saddle boundary was essential for the `Join` command to succeed. Additionally, verifying surface normal orientations and maintaining a watertight surface boundary before converting the geometry into a solid in `PartBody` took iterative checks. Overall, managing surface intersections, controlling trim orientations, and ensuring watertight surface continuity were the primary challenges during development.

# SOLID MODELS:

<img width="1600" height="717" alt="212224080007_gsd_2" src="https://github.com/user-attachments/assets/f8ccff92-37f8-414a-8deb-e15e9765c7ec" />


# INFERENCE:
The conical transition nozzle developed in 3DEXPERIENCE demonstrates how Generative Shape Design surface features—such as Revolve, Extrude, Split/Trim, and Join—can be combined to build complex intersecting geometries that are difficult to achieve with standard solid primitives alone. It highlights the importance of accurate reference planes, complete surface intersections, and watertight surface joins when transitioning from wireframe and surfaces to a solid `PartBody`. Overall, this exercise strengthens practical proficiency in surface modeling and hybrid GSD–Part Design workflows within the 3DEXPERIENCE platform.
