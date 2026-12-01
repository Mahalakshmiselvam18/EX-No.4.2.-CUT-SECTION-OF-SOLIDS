# EX No.4.2. CUT SECTION OF SOLIDS
## DATE:01-12-2026

## AIM: 
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP-1: Set up the design

Open Fusion 360 and start a new design.
Set the units to mm and save the file as Ex 4.2.

STEP-2: Draw the base and stem profile

Select Create Sketch and pick the Front (XZ) plane.
Draw a vertical centerline through the origin as the revolve axis.
Draw the base as a thin triangle from the axis out to a radius of 13.66 mm (Ø27.32), 1.48 mm high at the centre.
Draw the stem as a 1.23 mm wide strip (half of Ø2.46) rising 13.80 mm from the base.

STEP-3: Draw the outer bowl curve

From the top of the stem, draw a Fit Point Spline or Three-Point Arc curving outwards.
End it at the rim with a radius of 22.61 mm (half of Ø45.22) at a height of 34.87 mm.
Close the top with a horizontal line back to the centerline.
![image](https://user-images.githubusercontent.com/113594316/198826239-a3d6ffd5-d409-46b0-ba88-3312e89e9834.png)
STEP-4: Draw the inner bowl curve

Draw a second curve inside the first, ending at a rim radius of 21.13 mm (half of Ø42.26).
Use Offset by about 1.5 mm if you want an even wall thickness.
Close the profile at the rim and at the stem top.
Click Finish Sketch.


![image](https://user-images.githubusercontent.com/113594316/198826244-f377f387-16af-4f89-a57d-1808083ce178.png)
STEP-5: Revolve the profile

Select Revolve from the Create menu.
Choose the closed profile and set the axis to the centerline.
Set the angle to 360° and press Enter.

STEP-6: Smooth the edges

Use Fillet (0.3 mm) on the rim edge.
Add a small fillet where the stem meets the bowl and the base.

![image](https://user-images.githubusercontent.com/113594316/198826250-0e2f4985-18d7-4a07-8b1e-9c9fab11ea41.png)
STEP-7: Add the glass look

Apply the Glass (clear) appearance from the Appearance library.
Set the visual style to show the transparency.


![image](https://user-images.githubusercontent.com/113594316/198826257-ccfcfd0c-040a-459e-bb9f-93c375f9177f.png)
STEP-8: Check the model

Use the Measure tool to confirm the height of 34.87 mm and the base diameter of 27.32 mm.
Compare the shape with the isometric view.

STEP-9: Create the drawing sheet

Go to File > New Drawing > From Design and choose ISO, A3, with a scale such as 2:1 so the small part fills the sheet.
Insert the Front and Isometric views.
Add dimensions and centrelines, and fill in the title block (Ex 4.2).
Export as PDF.
![image](https://user-images.githubusercontent.com/113594316/198826270-d55912b8-0a02-4b36-acb2-02e9b4b328fd.png)
 ![image](https://user-images.githubusercontent.com/113594316/198826282-7a4844a8-0cb2-4573-8940-9a60356b7d04.png)

## INPUT:

![image](https://user-images.githubusercontent.com/113594316/199409656-c021c100-857a-4ae4-9752-9ae59465c9c2.png)

## OUTPUT:
<img width="1240" height="848" alt="edm 4 2" src="https://github.com/user-attachments/assets/ed9ebe48-ddc1-4f42-9918-f85585608bc1" />


## RESULT:
Thus, the cut section for solid model is created.


