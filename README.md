# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:16.11.26

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEEDURE:
STEP 1: Create a new Fusion design
1. Open Autodesk Fusion and select File > New Design.
2. In the Browser on the left, expand Document Settings.
3. Check the active units and change them to mm if needed.
4. Save the design using File > Save, and give it a name such as Table.
5. Use the ViewCube to become familiar with the top, front, and side views.
6. <img width="292" height="227" alt="Screenshot 2026-11-17 203411" src="https://github.com/user-attachments/assets/d6c2bbc4-6310-402f-85ff-3c478e76266b" />

STEP 2: Sketch the tabletop outline
1. Select Create Sketch from the toolbar.
2. Select the XY plane, which will be the tabletop’s horizontal plane.
3. Select Create > Rectangle > Center Rectangle.
4. Click the origin to place the center of the tabletop.
5. Move the pointer away from the origin and click again to draw a square.
6. Press D for Sketch Dimension, select one side, and enter the tabletop length.
7. Dimension the adjacent side to the same value so the outline is square.
8. Select Finish Sketch.
9.  <img width="472" height="251" alt="image" src="https://github.com/user-attachments/assets/5337246d-4529-421c-97e5-45705748e76b" />


STEP 3: Extrude the tabletop
1. Select Solid > Create > Extrude, or press E.
2. Select the square profile you just sketched.
3. Enter the tabletop thickness in the Distance box.
4. Set Operation to New Body.
5. Check the preview to make sure the tabletop grows upward from the sketch plane.
6. Select OK.
   
STEP 4: Start a sketch for the first leg
1. Rotate the model so you can see its underside.
2. Select Create Sketch, then click the underside face of the tabletop.
3. Select Create > Rectangle > Two-Point Rectangle.
4. Draw a small square near one corner, leaving a little space between the leg and the tabletop’s outer edges.
5. Press D and set the leg’s width and its distance from the two nearby edges.
6. Select Finish Sketch.
7. <img width="1618" height="95" alt="Screenshot 2026-11-16 024154" src="https://github.com/user-attachments/assets/acc961cc-ff57-47ee-aa38-8a005c32fdf0" />

   
STEP 5: Extrude the first leg
1. Press E to open the Extrude command.
2. Select the square profile for the leg.
3. Enter the leg length so it extends downward from the tabletop.
4. Set Operation to Join so the leg connects to the tabletop.
5. Check the direction arrow. If it points upward, flip the direction.
6. Select OK.
7. <img width="437" height="522" alt="Screenshot 2026-11-17 215440" src="https://github.com/user-attachments/assets/3b69697e-5f20-40e4-9fc3-18ad08fe66ba" />

   
STEP 6: Create the second leg with a rectangular pattern
1. Select Create > Pattern > Rectangular Pattern.
2. Set Pattern Type to Features.
3. Select the leg’s extrusion feature from the Timeline at the bottom.
4. Choose the direction along the tabletop’s length.
5. Set the quantity to 2 and enter the distance between the leg positions.
6. Check that the second leg appears at the opposite end of that side, then continue.
   
STEP 7: Add legs in the other direction
1. In the same pattern command, add a second direction along the tabletop’s width.
2. Set the quantity in that direction to 2.
3. Enter a spacing that places the legs near the other pair of corners.
4. Check the preview: there should be four legs, one near each corner.
5. Confirm that the legs stay within the tabletop edges.
6. Select OK to finish the pattern.
7.
   
STEP 8: Round the tabletop edges
1. Select Modify > Fillet.
2. Click the outside edges along the top of the tabletop.
3. Enter a small radius to create the softened edge shown in the image.
4. Review the preview to check that the tabletop still has a flat top.
5. Reduce the radius if it rounds too much of the tabletop.
6. Select OK.
7. .<img width="270" height="283" alt="Screenshot 2026-11-17 162307" src="https://github.com/user-attachments/assets/e1024e89-8b84-4b35-81ff-b4b2c7a219b7" />


   
STEP 9: Check the model
1. Use the ViewCube to inspect the model from the top, front, and side.
2. Return to the isometric view and compare it with the image.
3. Check that the tabletop is square and the four legs are in the corner areas.
4. Confirm that each leg reaches the same distance below the tabletop.
5. Make sure the tabletop’s top surface is flat and its edges are gently rounded.
6. If a leg is misplaced, right-click its sketch or pattern in the Timeline and choose Edit.
   
STEP 10: Save the finished design
1. Press Ctrl+S or select File > Save.
2. Confirm the file name and save location.
3. If you need to submit a picture, leave the model in an isometric view and take a screenshot.
4. <img width="492" height="526" alt="Screenshot 2026-11-17 162539" src="https://github.com/user-attachments/assets/d6f810e3-53d4-4fc4-a775-3f3c9c49a448" />


   



## INPUT
<img width="807" height="767" alt="Screenshot 2026-11-17 003238" src="https://github.com/user-attachments/assets/a7c1ab3b-9704-45a9-8fe4-70b186b205e8" />



## OUTPUT
<img width="1393" height="697" alt="Screenshot 2026-11-17 003151" src="https://github.com/user-attachments/assets/24354a6b-375a-4b8c-aec4-cd7e2fcd5b36" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.
