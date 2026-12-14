# surface-modelling-
# Surface Modelling of a Twist Drill Bit in CATIA (3DEXPERIENCE) – Generative Shape Design

## Aim
To model a twist drill bit with a cylindrical shank, helical flutes and a conical cutting tip using the **Generative Shape Design** app of 3DEXPERIENCE CATIA. The wireframe and surface tools (helix, sweep, extrude, revolve, split, join) are used to build the geometry.

## Procedure
1. Log in to the 3DEXPERIENCE platform, select the collaborative space and open the **Generative Shape Design** app. A new **3D Shape** is created with the xy, yz and zx planes and a geometrical set.
2. Select the **xy plane** and draw a circle with the **Sketch** tool. Dimension it to the drill diameter and exit the sketch.
3. Use **Extrude** (Surface) to generate the cylindrical surface of the required length, forming the shank and the fluted body.
4. Create a **Helix** curve (Wireframe) around the drill axis. Define the starting point, axis, pitch, height and direction (right-hand). This curve guides the flute.
5. Draw the **flute profile** (a small circular or U-shaped section) in a plane at the start of the helix, placed on the outer surface of the cylinder.
6. Create the flute surface with **Sweep** (explicit profile, with the helix as the guide curve) to get the smooth helical surface.
7. Use **Split** or **Trim** to cut the cylindrical surface with the swept flute surface, removing the flute portion.
8. Use **Rotate** or **Symmetry** to create the second flute 180° opposite, giving the twin-flute form of the drill.
9. Build the **cutting tip** by sketching a triangular profile on a plane through the drill axis and using **Revolve** to create the conical surface (point angle about 118°).
10. Use **Join** to combine the shank, flute and tip surfaces into one continuous surface, and apply **Fillet** to the edges where needed.
11. Use **Close Surface** or **Thick Surface** to convert the joined surfaces into a solid, if a solid body is required.
12. **Update** the model, check it in shaded and wireframe views, and **Save** the part.

## Result

The twist drill bit was modelled using surface modelling in Generative Shape Design. The specification tree shows the 3D Shape with its reference planes and geometrical content. The 3D view shows a plain cylindrical shank at the bottom, a body with smooth continuous helical flutes along its length, and a pointed cutting tip at the top. The helix-guided sweep produced the characteristic twisted geometry of a real drill bit.

https://drive.google.com/file/d/1h8uIJ0xrNgo8VpE1WlKbTeCPFYcukhv6/view?usp=drive_link


<img width="1917" height="1078" alt="Screenshot 2026-12-10 133531" src="https://github.com/user-attachments/assets/970d7509-8a5e-43e4-88f3-3b5b0546cac2" />
