# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:21.11.26

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

##PROCEDURE:
 1. A new design was opened in the Design workspace, and a New Sketch was started on the Top (XY) Plane.
 2. The outline of the base plate was drawn with the Line tool, and the horizontal centre line was placed along the X-axis (origin line). 
 
 <img width="660" height="257" alt="Screenshot 2026-12-08 140039" src="https://github.com/user-attachments/assets/5043e392-8090-4aeb-a940-435365fa5595" />

 3. Using the Sketch Dimension tool, the top edge was dimensioned as 22.00mm, the slanted side edge as 20.00mm, and the vertical height from the origin line to the top edge as 17.60mm.
 4. The right vertical edge was set to 30.30mm and the lower vertical edge to 14.10mm. The slanted edge at the bottom was set to 18.85mm, and the bottom edge to 15.98mm.
 5. Using the Center Diameter Circle tool, a circle of Ø17.00mm was made and positioned 13.00mm from the left edge on the origin line.
 6. Using the Center Diameter Circle tool, six mounting holes of Ø3.00mm were made. Two were placed at the top, 4.00mm from the top edge and 5.00mm apart. Two were placed at the bottom, 4.00mm from the bottom edge, with a 2.75mm offset. Two were placed on the side edges, 7.00mm from the edge and 10.30mm away from bottom edge of the 30.30mm line. 
 7. The sketch was checked in the Sketch Palette (Status: Under-Constrained), and Finish Sketch was clicked. 
 8. The Extrude command was selected from the Create panel, and the base profile was selected, leaving the Ø17.00mm circle and the Ø3.00mm holes as open regions.
 9. Start was set to Profile Plane, Direction to One Side, Extent Type to Distance, and Distance to 3 mm. 
 10. Operation was set to New Body, and OK was clicked. The body was renamed BASE:1 in the Browser. 

 <img width="415" height="205" alt="Screenshot 2026-12-08 135752" src="https://github.com/user-attachments/assets/eb0ebdf4-7aa8-4056-b3ad-77f91356798e" />

 Spur Gear (sketch 2):
 
 1. The Spur Gear add-in was opened (Utilities tab → Add-Ins → Spur Gear). The number of teeth was set to 24, and a gear component was generated at the origin. 
 2. The add-in created the Spur Gear 24 teeth:1 component, and enter the details given in the picture above. . Its timeline includes the Base Circle, Extrude1, Gear Tooth, Extrude2, Fillet1, C-Pattern1 and Diametral Pitch Circle features. 
 3. A new sketch was created on the gear's top face, and the gear was shown in Top view. 
 4. The Center Diameter Circle tool was used to make a Ø3.00mm hole, placed 31.00mm horizontally from the gear centre (origin) using the Sketch Dimension tool.
 5. A Ø8.00mm circle was made concentric with the hole, so that the end of the arm was rounded. 
 6. Two Lines were drawn tangent to the Ø8.00mm arc, using the Tangent constraint, and extended toward the gear teeth. 
 7. Trim the excess line.
 
 <img width="478" height="102" alt="Screenshot 2026-12-08 133233" src="https://github.com/user-attachments/assets/359692db-d58f-4997-b87f-947a2d8afcd3" />

 8. The arm outline was closed at the gear end so that it followed the tooth profile. Finish Sketch was then clicked.
 9. The Extrude command was used, and the arm profile was selected. 
 10. Distance was set to −3.00 mm so that the arm lay in the same thickness as the gear. 
 11. Operation was set to Join, and OK was clicked. The arm and the gear became a single body. 

<img width="438" height="212" alt="Screenshot 2026-12-08 135735" src="https://github.com/user-attachments/assets/5afdde99-d9ff-4a01-9d0c-5922fb9a5fca" />

 Gear join (sketch 3): 
 
 1. A new sketch was started on the Top Plane, and the other bodies were hidden. 
 2. Two circles of Ø7.00mm were drawn at the ends of the link, and a Ø3.00mm hole was drawn concentric inside each using concentric circle constraint.
 3. The distance between the two circle centres was set to 31.00mm using the Sketch Dimension tool. 
 4. Two horizontal Lines, offset 1.50mm from the centre line, were drawn tangent to both Ø7.00mm circles. This formed a bar of 3.00mm width, and Finish Sketch was clicked. 
 5. The gear join profile was selected in the Extrude command.
 6. Distance was set to 3 mm, and Operation was set to New Body. 
 7. OK was clicked, and the body was renamed GEAR JOIN:1.
 
 
 <img width="350" height="166" alt="Screenshot 2026-12-08 135747" src="https://github.com/user-attachments/assets/9e9173d8-4229-4649-9ab7-f4318503096f" />

 Clamp (sketch 4):
 1. A new sketch was made on the Top Plane. A slot shape is made using the slot constraint,  with two Ø3.00mm holes was drawn, with a Ø10.00mm circle forming the rounded end of the slot. 
 2. The jaw arm was drawn with the Line tool, starting tangent to the slot. The arm length was dimensioned as 34.39mm, and the bend angle as 157.7° using the Angular Dimension.
 3. A 1.95mm offset was applied, and Finish Sketch was clicked.
 4. The Extrude command was used, and the clamp profile was selected, leaving the two Ø3.00 holes open. Distance was set to 3 mm. 
 5. Operation was set to New Body, and OK was clicked. The body was renamed CLAMP:1. 
 
 <img width="350" height="190" alt="Screenshot 2026-12-08 135724" src="https://github.com/user-attachments/assets/cf8bfe08-347f-4fdb-a72b-f772eedca70a" />

 Assembling: 
 1. Copy paste all the components we made except for the base, and name them SPUR GEAR:2, GEAR JOIN:2, and CLAMP:2.
 2. The BASE:1 body was made visible again, and all components were arranged in the Top view. 
 3. In the Assemble panel, Joint was used to define the connections. The gears were meshed with each other, and the gear, link and clamp were connected using revolute joints at the Ø3.00mm holes. 4. While you are in the joint constraint, select the edges of the 2 joints and, go to motion, and set motion to revolute along the z-axis.
 
 RESULT:


<img width="772" height="385" alt="Screenshot 2026-12-08 133855" src="https://github.com/user-attachments/assets/13e923a9-ad03-486b-9102-a9bd14da02f9" />

 
 OUTPUT:


Thus, a design of various parts of a mechanical component and assemble it using a bottomup approach in orthographic view has been done
 
