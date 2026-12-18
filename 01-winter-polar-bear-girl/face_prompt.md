FACE TASK. A Blender 5.3 scene holds collection "REFERENCE" (the original figurine: kneeling girl in a polar-bear hood, 1.0 m tall, facing -Y) and collection "RECON" (a reconstruction of it, finished except the face). In RECON the face is the object "Face layout": a blank skin-coloured head shape. Write ONE complete Python script (bpy, bmesh, mathutils only) that gives RECON a face matching the reference face.

The reference face (see the images and the measurements below): semi-realistic young woman, head tilted strongly to her right (the viewer's left eye is about 2.8 cm lower than the other) and turned slightly. Large almond-shaped blue-grey eyes with dark upper lashes and eyeliner, soft brown-pink eye shadow, thin light brows mostly hidden by the silver bangs, a small straight nose with a soft rounded tip, full glossy pink lips with an open-lipped smile (upper teeth not visible, a hint of tongue tip at the centre), soft cheeks with light blush, narrow chin, pale porcelain skin.

Rules:
- Build only face/head geometry: reshape or replace "Face layout" and add eyes, lids, lashes, brows, nose, lips, etc. as new objects in RECON (name them "Face • ..."). Do not touch any other RECON object or the reference.
- Every vertex and colour from your own code. Do not copy, duplicate, link, shrinkwrap to, bake from or read pixels of the reference mesh, materials or images. You may read nothing from REFERENCE in the script; use the measurements below.
- Put the features at the measured world positions (the face is not frontal: follow the tilt). Smooth skin (subdivision, no facets). Eyes: white sclera, blue-grey iris with a darker rim and dark pupil, a small highlight, upper lid crease, thick dark upper lash line, thin lower lashes. Lips with gloss. Subtle blush and eye shadow via procedural colour on the skin.
- The script must be re-runnable: start by deleting every object whose name starts with "Face • " and restore "Face layout" from a stored copy if you change it (store its original mesh under the name "Face layout ORIGINAL" on first run, hidden).
- No cameras, lights or world. Print a short summary at the end.

[Measurements attached: positions of the eyes, eye corners, brows, nose tip and bridge, mouth centre and corners and chin on the reference, plus a 21x21 depth map of the face.]
