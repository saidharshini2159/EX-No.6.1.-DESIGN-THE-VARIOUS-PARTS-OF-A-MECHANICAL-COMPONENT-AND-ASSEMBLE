# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:07-12-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

STEP-1: Start the Sketch Command
• Open Autodesk Fusion 360.
• Create a new design and save it as EDM EX 6.1.
• Select Create > Create Sketch to begin the modelling process.
<img width="676" height="707" alt="Screenshot 2026-11-16 015952" src="https://github.com/user-attachments/assets/4c3c3069-7ffb-41df-b9dc-947cbe5961ca" />

STEP-2: Select the Sketch Plane
• Select the XY Plane (Top Plane) from the Origin section.
<img width="235" height="250" alt="Screenshot 2026-11-16 181952" src="https://github.com/user-attachments/assets/aaa57227-2819-434d-ab9d-b42fd4eb160e" />

• The sketching workspace will appear on the selected plane.
• Make sure the origin is visible before starting the sketch.

STEP-3: Create the Base Plate Profile
• Select Create > Line and draw the symmetrical pentagonal base plate boundary within the 140.02 mm overall width reference.
<img width="272" height="475" alt="Screenshot 2026-11-16 015558 - Copy" src="https://github.com/user-attachments/assets/54193c4e-0f71-442f-8205-14638541d79e" />

• Select Create > Circle > Center Diameter Circle to place the two Ø4 mm mounting holes at the bottom corners and the two Ø6 mm outer pivot holes.
<img width="592" height="491" alt="Screenshot 2026-11-16 020302" src="https://github.com/user-attachments/assets/351a09e0-0087-4b07-af05-521b0ed8f926" />

• Add the two central gear pivot bosses/holes symmetrically near the center.
• Ensure the outer boundary forms a closed profile.

STEP-4: Create the Spur Gears
• Go to Utilities > Add-Ins > Scripts and Add-Ins and run the built-in SpurGear script (or sketch a pitch circle of radius R15).
• Generate two identical spur gears positioned at the two central pivot points on the base plate so their teeth mesh properly.
• On each gear, select Create > Line and Create > Arc to sketch the integrated extension arm with a tip radius of R6 and a pivot hole of Ø6 mm.

STEP-5: Create the Outer Links and Gripper Jaws
• Select Create > Line and Create > Circle to sketch the two outer connecting links with rounded ends (R5 / R6) and Ø6 mm pin holes at both ends.
• Sketch the left and right gripper jaws extending upward to match the 197.92 mm and 194.05 mm overall assembly dimensions, maintaining a 54.62 mm jaw opening clearance.
• Use Modify > Fillet to apply the R3 fillet at the inner gripping tips and R5 / R6 fillets at the pivot corners.
<img width="718" height="642" alt="スクリーンショット 2026-12-06 171946" src="https://github.com/user-attachments/assets/50e5d0b5-ff69-4720-b9ae-5902edfe05af" />

• Add the Ø6 mm pivot holes at the base of each jaw where they connect to the gear arms and outer links.

STEP-6: Apply Dimensions and Constraints
• Select Create > Sketch Dimension (Shortcut: D).
<img width="707" height="641" alt="スクリーンショット 2026-12-06 162715" src="https://github.com/user-attachments/assets/4560fd9e-df41-4a51-97b9-2415ebb3bb86" />

• Click on the required lines, circles, and arcs to apply the exact dimensions (140.02 mm, 197.92 mm, 194.05 mm, 98.24 mm, 78.91 mm, 64.39 mm, 54.62 mm, R15, R6, R5, R3, Ø6, and Ø4).
• Apply suitable constraints such as Horizontal/Vertical, Coincident, Symmetric, and Equal so the left and right sides match.
• Check the sketch carefully to ensure all profiles are closed and properly constrained.

STEP-7: Finish the Sketch
• After completing all required 2D profiles, click Finish Sketch on the toolbar.
<img width="532" height="217" alt="finish" src="https://github.com/user-attachments/assets/cffe7bd3-5e36-4732-a463-777e78d03559" />

• Check whether all sketch profiles are properly closed (shaded light blue).
• Return to the Solid workspace to begin creating the 3D components.

STEP-8: Extrude the Base Plate
• Select Solid > Create > Extrude (Shortcut: E).
• Select the base plate sketch profile (excluding the Ø4 mm and Ø6 mm holes).
• Enter the required thickness (approx. 4 mm, within the 18 mm total assembly height).
• Set the Operation to New Component (or New Body) and click OK.

STEP-9: Extrude the Spur Gears and Outer Links
• Turn the sketch visibility back On in the Browser tree.
• Select the two Spur Gear profiles (with their integrated arms) and click Extrude.
<img width="665" height="711" alt="Screenshot 2026-11-16 020756" src="https://github.com/user-attachments/assets/19b18277-873c-46af-b7da-53a710e1caa3" />

• Enter the gear thickness, set the Operation to New Component, and press Enter.
• Repeat the Extrude command for the two Outer Connecting Links as separate New Components.

STEP-10: Extrude the Gripper Jaws and Pivot Pins
• Select the Left and Right Gripper Jaw profiles and click Extrude.
• Enter the required extrusion height (including the stepped upper jaw profile shown in the top and isometric views) and select New Component.
• Extrude the Ø6 mm cylindrical pivot pins through all linkage joints so the total stack height equals 18 mm.

STEP-11: Apply Joints and Inspect the 3D Assembly
• Select Assemble > Joint (Shortcut: J) and apply Revolute joints to the gears, outer links, and gripper jaws.
<img width="743" height="542" alt="スクリーンショット 2026-12-06 171838" src="https://github.com/user-attachments/assets/86cdc4db-4901-4c38-9ebd-f264ad27fb2a" />

• Select Assemble > Motion Link to connect the two spur gears in a 1:1 reverse ratio so the jaws open and close together.
• Rotate the model using the ViewCube to verify the top, front (18 mm height), and isometric views.

STEP-12: Create 2D Drawing and Save
• Click File > Save (Shortcut: Ctrl + S) to save the 3D assembly.
<img width="725" height="372" alt="スクリーンショット 2026-12-06 091807" src="https://github.com/user-attachments/assets/30e86d50-51cc-48b7-98e0-cd3f11e974b4" />

• Go to Design > Drawing > From Design to place the Top, Front, and Isometric views, add dimensions, and fill in the title block 



## INPUT: 
<img width="938" height="556" alt="スクリーンショット 2026-12-07 175628" src="https://github.com/user-attachments/assets/b20083c0-f341-4af8-9dca-bf236af88ef7" />

## OUTPUT:
<img width="972" height="692" alt="スクリーンショット 2026-12-07 183114" src="https://github.com/user-attachments/assets/5e610b18-584e-4243-a64c-e1ed724eabb6" />



## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
