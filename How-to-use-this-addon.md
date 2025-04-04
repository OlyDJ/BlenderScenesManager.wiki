# Blender Scenes Manager tutorial

## Essential information

BSM is a complete scenes interface replacement for Blender, and the way it works is completely different. As a Blender user, you are going to look at Outliner and Properties panels for any change you want to do. So my recommendation is to get rid of those panels, because you instinctively will look at them until you familiarize with BSM interface. The fact that you need to open the scene/view layer to change what you want leads to always look to Outliner and Properties, so get rid of them, or do not look at them. You only need Outliner in order to organize collections and objects. And you only need Properties to change object properties.

## Starting BSM interface

![Captura de pantalla 2025-04-01 a las 9 28 35](https://github.com/user-attachments/assets/9f2b4715-8b79-4dde-b096-340e240dd4af)

In BSM panel, press "Start Interface" button, and it will setup your project. Then instead of Start button you will find "Stop Interface" button. You can start and stop BSM whenever you want. It also contains "Re-link" button, which will repair links between BSM and Blender in case something goes wrong (you will see if something is wrong if you find "Re-link" in any item of any list).

![Captura de pantalla 2025-04-01 a las 9 28 51](https://github.com/user-attachments/assets/c8c7889b-73bc-44fa-b913-502d5144650b)

Once BSM is started, it will show Scenes, View Layers, Collections and Extras panels.

## Scenes Panel

![Scenes_01](https://github.com/user-attachments/assets/b44b082f-e47b-4287-b03f-cb7ef11b1d63)

Here you will see your current scenes, and change whatever you want of them.

![Scenes_02](https://github.com/user-attachments/assets/c8db3c05-64f1-4bf1-a4b8-7e1f7277d2ea)

The header contains the name of selected scene in list. It also has a dot before the name, which will be red if selected scene is current scene in the project. This lets users to collapse the panel and focus on other panels while knowing which scene you are changing options. After the name you will find a button with basic information about Scenes panel. This applies for View Layers and Collections panels too.

![Scenes_03](https://github.com/user-attachments/assets/447cf55e-095b-41be-8782-13b74c3b966e)

This is the main panel. Selected scene will change all BSM panels. All items have the scene icon, but the current one (this way you know which one is opened). You can rename them by double clicking.

### Scene Settings

![Scenes_04](https://github.com/user-attachments/assets/d9422e8b-e444-4a24-bf1b-8a53cfe491c8)

At the right of each item there are some buttons:

- The first one (Link icon) is to know if that scene is linked to another (when you create linked scene). When you select one scene that had been used to create another one, you will see that icon. And the scenes that had been linked with will show "Unlink" icon (you can see it in previous image). That is just information, it does nothing else.
- The second one (Scene icon) will open that scene (like when you switch from one to another on Blender).
- The third one (Cancel icon) will remove that scene, after confirmation.

![Scenes_05](https://github.com/user-attachments/assets/32f3335a-fc45-4817-a040-09df4fc9701e)

At the right of the list you will find buttons to create scenes (in order):

- Create new scene.
- Create new scene with selected scene settings (selected scene, not current scene).
- Create new linked scene with selected scene (selected scene, not current scene).
- Create new full scene from selected scene (selected scene, not current scene).

![Scenes_06 copy](https://github.com/user-attachments/assets/8161cdd7-60b8-476c-b3d7-50250326e36c)

At the bottom you will find "Show Scene Properties" button, which will show all Scenes related properties. Those properties will be for selected scene, not current one. Instead of buttons in the left side (like Blender), they are placed in tabs under "Show Scene Properties".

![Scenes_07](https://github.com/user-attachments/assets/9d08b011-d6c8-44f6-b237-1407522c8409)

Almost everything is interactive with selected scene, but some. "Rigid Body" and "Custom Properties" of Scenes Properties, as well as "Custom Properties" of World Properties will need to switch to selected scene before any change. You will find a button to switch to it if necessary. 

## View Layers panel

![ViewLayers_01](https://github.com/user-attachments/assets/7a0d533b-3b0c-4683-a63d-37a2cc1bfd41)

Here you will see your current view layers, and you can change whatever you want of them.

![ViewLayers_02](https://github.com/user-attachments/assets/7990755d-26f1-4d3a-8cd6-aa0147f8dc3a)

View Layers items will act like Scene items.

### View Layers Settings

![ViewLayers_03](https://github.com/user-attachments/assets/4a1cedbe-f87c-43f1-b5be-e474bc045789)

At the right of each item there are some buttons:

- The first one (Enable icon) will "Enable" or "Exclude" that View Layer in renders.
- The second one (View Layer icon) will open that View Layer (like when you switch from one to another on Blender).
- The third one (Cancel icon) will remove that View Layer, after confirmation.

![ViewLayers_04](https://github.com/user-attachments/assets/fdff7571-4f9a-47bd-a2e3-c1260158fceb)

At the right of the list you will find buttons to create View Layers (in order):

- Create new View Layer. It will show a list in which you can select to create:
    - New view layer, with all collections enabled.
    - New view layer with selected View Layer settings (selected View Layer, not current View Layer).
    - Blank view layer, with all collections disabled.
    - New from object/collection, which will be named as the first selected object or collection. Also gives the option to set those objects/collections as Holdout or Indirect Only.
- Move View Layer one item up to change View Layers order.
- Move View Layer one item down to change View Layers order.

![ViewLayers_05](https://github.com/user-attachments/assets/4692cd9d-a41d-44c8-a212-64874a07d19e)

Right down of the list there is "Show View Layer passes" button. Again, this will change passes on selected View Layer, not current one. You can even change passes for a view layer in other scene, by selecting it in Scenes panel.

#### Change View Layers order:

![Captura de pantalla 2025-04-01 a las 9 47 02](https://github.com/user-attachments/assets/c61b8620-ff5f-4a58-9402-16ab340191a6)

Just press Up or Down buttons to organize your View Layers, and press "Change order" button to apply it. When changing View Layers order, the rest of options will be disabled, until you Apply new order or Restore order. Depending on the amount of View Layers and their amount of data, this operation can take a while to finish.

## Collections panel

![Collections_01](https://github.com/user-attachments/assets/23961c68-08c4-42f9-88b6-c6c236e8ef54)

Here you will see your current collections. It only shows collections, and it does not let users to move them, only rename them. Note that it doesn't matter which collection is selected.

### Collections Settings

![Collections_02](https://github.com/user-attachments/assets/d7ab4c15-ccee-44e5-856d-fbaf51c5be86)

At the left of each item you have a "Expand/Collapse" button.

At the right of each item there are some buttons (basically the options Outliner offers):

- The first one (Enable icon) will "Enable" or "Disable" that Collection in selected View Layer.
- Hide in Viewports.
- Disable in Viewports.
- Disable in Render.
- Holdout.
- Indirect Only.

At the right of the list you will find two buttons:

- Expand all collections.
- Collapse all collections.

## Extras panel

![Captura de pantalla 2025-04-04 a las 17 01 43](https://github.com/user-attachments/assets/e9700f5a-8e31-4c20-95ec-785db9be5fdc)

Here you will find some extra options: my new Camera Culling system, EXR Auto Composition Nodes, Panel add-on rename and Documentation links.

### Camera Culling

This system uses Geometry Nodes. I like to use it on big projects, where the amount of faces in the scene makes blender to freeze while loading all data for each property change, current frame change, etc. It updates automatically based on Active Camera, and it is linked to its options. This means that you can change "Resolution", "Focal Length" and "Clip End" and everything will be updated. All options are animatable.

![Captura de pantalla 2025-04-04 a las 17 01 50](https://github.com/user-attachments/assets/a1ca0213-12e9-42de-bf5b-23f015e46370)

First of all enable it. An empty list is showed, with "Add objects" button at the bottom.

![Captura de pantalla 2025-04-04 a las 17 01 56](https://github.com/user-attachments/assets/33f49b7d-3bd3-4ec1-b348-3ad69b50b7fb)

For this example I've used a cube, an sphere, suzanne and a plane (all of them "out of the box", no changes at all). Note that the plane only contains 1 face. Now you can select objects (Geometry Nodes compatible) or collections (or both), and press "Add objects".

![Captura de pantalla 2025-04-04 a las 17 02 24](https://github.com/user-attachments/assets/2f3b1aa9-0afe-47ef-90bc-0a92ea1674ca)

When an object is added, more options will be available at the bottom.

#### Objects Settings

![CC_Settings_1](https://github.com/user-attachments/assets/c6c50f7e-56e8-41e5-bb0d-46f0355b69fc)

- Subdivide Mesh. 0 by default, it is useful for objects with low resolution (like the single face plane).
- Subdivision Surface. 0 by default, it is useful to get rid of sharp edges (depending on Subdivide Mesh value).
- Shade Smooth. False by default, I needed for some situations, so here it is.

#### Camera Settings

![Captura de pantalla 2025-04-04 a las 23 41 10 copy](https://github.com/user-attachments/assets/a6032a16-d492-4047-bb61-8033587330b3)

- Show Camera guide. Useful for setup the scene.
- Root X Scale. The X scale of the camera side.
- Root Y Scale. The Y scale of the camera side.
- Tail X Scale. The X scale of the other side.
- Tail X Scale. The Y scale of the other side.
- Distance. Max view distance (already linked to "Clip End" camera property) 

![Captura de pantalla 2025-04-04 a las 17 04 28](https://github.com/user-attachments/assets/61500f63-2418-4656-a045-0187aeba8c5a)

With this options you can setup the crop size accordingly to your needs along your scene.

![Captura de pantalla 2025-04-04 a las 17 05 35](https://github.com/user-attachments/assets/b96e201a-be99-4264-82f9-1d51ddc840a2)

### Create Composition Nodes

![Captura de pantalla 2025-04-04 a las 17 06 40](https://github.com/user-attachments/assets/8a324d01-5fcf-468b-a592-0279ae490fad)

Before starting, make sure "OpenEXR MultiLayer" is set as the output format under Output > Output > File Format in Properties. And of course you can only load OpenEXR MultiLayer files. On any project, even a new one, select first EXR image of the sequence you want to compose in "Composition Node" panel.

![Captura de pantalla 2025-04-04 a las 17 10 21](https://github.com/user-attachments/assets/e44af550-a678-4632-a6df-0bb93f45c3aa)

All layers will be shown in the list. NOTE: if there are no layers in the list, just move the cursor over the panel, and it will refresh it.

![Captura de pantalla 2025-04-04 a las 17 10 42](https://github.com/user-attachments/assets/b1d9bfa3-6ff1-4788-96a2-afd4490bc819)

You can change the order if you want.

![Captura de pantalla 2025-04-04 a las 17 10 48](https://github.com/user-attachments/assets/32182895-5077-4ad9-803e-e16ef014702a)

Press "Create Composition node" button, and select the effects you want. Those nodes will be placed at the end, affecting all layers.

![Captura de pantalla 2025-04-04 a las 17 12 31](https://github.com/user-attachments/assets/63e4cc39-b892-4950-a826-e468d9a1488d)

Now in Composition Editor you will find a group named as the rendered image. All layers and its passes (Diffuse, Glossy, Transmission, Volume, including Direct, Indirect and Color) had been mixed to compose the final image. All nodes of each layer are framed, and frames have different colors. Perfect point to start compositing. 

### Add-on Settings

![Captura de pantalla 2025-04-04 a las 17 13 58](https://github.com/user-attachments/assets/938804f4-5420-4be1-b9cf-41d780f59a3b)

You can change BSM label in N-Side panel, useful if you have a lot of enabled add-ons.

![Captura de pantalla 2025-04-04 a las 17 14 09](https://github.com/user-attachments/assets/37e85388-9421-4a27-858f-77d9aa13768a)

### Documentation Links

![Captura de pantalla 2025-04-04 a las 17 14 17](https://github.com/user-attachments/assets/072e6ed9-6c54-4bfb-b508-8bef009a987b)

Here you have some tutorials and BSM Documentation links. 


That's all!


