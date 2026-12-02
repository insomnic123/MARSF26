# Creeper Rocket Design 🧨🚀

This project was developed for TMET MARS F26, but did not make it to the manufacturing step due to unforeseen circumstances. Expected resubmission for W27.

## Rocket Overview

| | |
|---|---|
| Length | 965.2 mm (38 in) |
| Diameter | 83.06 mm (3.27 in) body tube |
| Nose cone | 203.2 mm ellipsoid, 3D printed, 3 in shoulder |
| Body tube | 762 mm cardboard tube |
| Fins | 3 trapezoidal fins, 1/8 in aircraft birch plywood, through-the-wall |
| Motor | Cesaroni Pro29 93G80-14A in an 8 in, 29 mm motor tube |
| Centering rings | 2 × 1/4 in birch plywood |
| Recovery | 36 in ripstop nylon parachute on a 170 in, 15 mm tubular nylon shock cord |
| Launch guide | 2 Delrin rail buttons on a 120 cm rail |

The outer shape is derived from the OpenRocket file, with every other dimension being sized to the MARS W2026 competition guidelines. 

## AV Bay

<img width="268" height="501" alt="AV bay render" src="https://github.com/user-attachments/assets/f740835b-d246-4f51-8c4c-3a88daf35deb" />

The avionics are a custom ESP32-S3 flight computer that was provided and a 3.7V 900 mAh LiPo (503450).

The AV bay sits comfortably inside the nosecone and comes out as one model, as follows:

- **Plate bulkhead (0.5 in PLA):** closes off the bottom of the shoulder and carries the electronics plate. Its 1/4 in eye bolt sits dead centre for the shock cord.
- **Electronics plate:** the board mounts on the front with M2.5 standoffs through its mounting holes. The battery sits in a tray on the back under a screw-on lid, on a hook-and-loop pad, with a 0.7 mm gap.
- **Nose cone bulkhead (0.5 in PLA):** a ring glued inside the nose cone with four weld nuts.
- **Bolts:** four long M3 bolts run from the plate bulkhead, up channels in the shoulder, into the weld nuts.

## Rocket Design

The rocket was simulated on OpenRocket, and the model was initially created in Blender, with further inspection occurring via Onshape.

You can view the Onshape model [here](https://cad.onshape.com/documents/f616996cf811972a629b35e6/w/17eb850e09ddeacffa6e7bb9/e/c1c2f7f3cfb6706efa76b407?renderMode=0&uiState=6af653603eb01bee9c4963b9).

<img width="395" alt="Rocket render" src="https://github.com/user-attachments/assets/18d0e542-2330-409c-9a76-afbce9138ce2" />
<img width="197" height="714" alt="Rocket side view" src="https://github.com/user-attachments/assets/1c1b9fa8-5f4a-42f4-b25e-981177e0cbe6" />

### Recovery

The shock cord runs from an eye bolt on the upper centering ring, through the parachute, to the eye bolt on the AV bay's plate bulkhead. The motor's ejection charge pushes the nose cone and AV bay off the body to deploy the chute.

### Flight Estimates

These are as per the .ork file, and are subject to change.

| | |
|---|---|
| Liftoff mass | ~1.23 kg |
| Stability | ~2.4 cal |
| Speed off the 120 cm rail | ~11 m/s |
| Apogee | ~200 m |
| Ejection delay | drilled to 5 s |
| Descent under the 36 in chute | ~6 m/s |
