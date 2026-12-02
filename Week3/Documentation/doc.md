# Element 5

What is Element 5?

Element 5 consists of a floating 3D crystal which contains several different elements.
The design includes a large crystal which is positioned in the middle of the scene, the crystal has a ring around it
as well as several smaller floating crystals hovering around it, the crystal is sitting on a circural 3D base.
The scene has different interactions that can be done including clicking the crystal to change it and its surrounding objects from
blue to ping as well as dragging the crystal to rotate it and using the mouse scroll wheel to zoom in and out.
#

# Code Extract

```typescript
// LIGHTING
const light = new BABYLON.HemisphericLight(
    "ambient",
    new BABYLON.Vector3(0, 1, 0),
    scene
);

light.intensity = 0.5;

const blueLight = new BABYLON.PointLight(
    "blueLight",
    new BABYLON.Vector3(0, 4, 0),
    scene
);

blueLight.diffuse = new BABYLON.Color3(0, 0.3, 1);
blueLight.intensity = 15;
blueLight.range = 12;

const purpleLight = new BABYLON.PointLight(
    "purpleLight",
    new BABYLON.Vector3(-4, 2, 2),
    scene
);

purpleLight.diffuse = new BABYLON.Color3(0.6, 0, 1);
purpleLight.intensity = 10;
```

This code creates three lights in the scene to make it look more realistic and colourful. The hemispheric light provides soft general lighting across the scene, while the blue point light shines from above the crystal, adding a bright blue glow. The purple point light is positioned to the side and adds a purple glow. The intensity controls how bright each light is, while the range determines how far the light reaches in the scene.
#

```typescript
// MAIN CRYSTAL
const crystal = BABYLON.MeshBuilder.CreatePolyhedron(
    "mainCrystal",
    {
        type: 2,
        size: 1.5
    },
    scene
);

crystal.position.y = 2.5;
crystal.scaling.y = 1.6;
crystal.material = crystalMaterial;

crystal.isPickable = true;
```

This code is what is used to create the main crystal as well as to set its sixe and positing, attached to it is the material that gives the crytals it's blue and purple color.
#
```typescript
// FLOATING RINGS
const ring1 = BABYLON.MeshBuilder.CreateTorus(
    "ring1",
    {
        diameter: 3.5,
        thickness: 0.04,
        tessellation: 64
    },
    scene
);

ring1.position.y = 2.5;
ring1.rotation.x = Math.PI / 2;
ring1.material = ringMaterial;

const ring2 = BABYLON.MeshBuilder.CreateTorus(
    "ring2",
    {
        diameter: 4,
        thickness: 0.035,
        tessellation: 64
    },
    scene
);

ring2.position.y = 2.5;
ring2.rotation.x = Math.PI / 3;
ring2.rotation.z = Math.PI / 4;
ring2.material = ringMaterial;

// SMALL FLOATING CRYSTALS
const smallCrystals = [];

for (let i = 0; i < 6; i++) {

    const smallCrystal = BABYLON.MeshBuilder.CreatePolyhedron(
        "smallCrystal" + i,
        {
            type: 2,
            size: 0.35
        },
        scene
    );

    const angle = (Math.PI * 2 / 6) * i;

    smallCrystal.position = new BABYLON.Vector3(
        Math.cos(angle) * 3,
        1.5 + Math.random(),
        Math.sin(angle) * 3
    );

    smallCrystal.material = crystalMaterial;

    smallCrystals.push(smallCrystal);
}
```
This code creates the main crystal and the objects surrounding it. The main crystal is positioned above the platform, stretched slia bit taller and given a material to control its appearance. The floating rings are created using torus shapes and rotated at different angles to surround the crystal. The loop creates six smaller crystals, placing them in a circular position around the main crystal at different heights so that the scene pops out more. All the crystals use the same material, giving the scene a consistent glowing appearance as well as for the colors to match when chenging its color.
#
```typescript
// ANIMATION
let time = 0;

scene.registerBeforeRender(() => {

    time += engine.getDeltaTime() * 0.001;

    // Main crystal rotation
    crystal.rotation.y += 0.01;

    // Floating movement
    crystal.position.y = 2.5 + Math.sin(time * 2) * 0.25;

    // Rotate the rings
    ring1.rotation.z += 0.01;
    ring2.rotation.y += 0.008;

    // Animate smaller crystals
    smallCrystals.forEach((item, index) => {

        item.rotation.y += 0.015;

        item.position.y =
            1.5 + Math.sin(time * 2 + index) * 0.4;

    });

});
```

This code animates the crystal scene continuously. It uses a timer to make the main crystal slowly rotate and move up and down, creating a floating effect. The two rings rotate at different speeds and angles to make the scene more dynamic. The smaller crystals also rotate and move up and down at different heights, making the entire scene look better and more interactable.
#

# Sources: 

Element 5:

- The small floating crystals were generated using ChatGPT - the code was restructured and changes were made after it was implemented.
- ChatGPT was also used to convert it to a concise file structure so that it could deployed to a standard web server because of some problems I faced when compiling it the other way. The code used in the terminal:
```typescript
bun build ./index.html --outdir ./dist --minify 
```
#

Web Page:

- The websites main structure was made using a YouTube Video by Cyber Warrior, most of the code elements were taken from the video and implemented into the html file: https://www.youtube.com/playlist?list=PLejKBGxF74J4ULIvBl0zYIc6LkpJxQuR7

