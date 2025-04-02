# Blender Scenes Manager tutorial

## Essential information

BSM is a complete scenes interface replacement for Blender, and the way it works is completely different. As a Blender user, you are going to look at Outliner and Properties panels for any change you want to do. So my recommendation is to get rid of those panels, because you instinctively will look at them until you familiarize with BSM interface. The fact that you need to open the scene/view layer to change what you want leads to always look to Outliner and Properties, so get rid of them, or do not look at them. You only need Outliner in order to organize collections and objects. And you only need Properties to change object properties.

## Starting BSM interface

![Captura de pantalla 2025-04-01 a las 9 28 35](https://github.com/user-attachments/assets/9f2b4715-8b79-4dde-b096-340e240dd4af)

In BSM panel, press "Start Interface" button, and it will setup your project. Then instead of Start button you will find "Stop Interface" button. You can start and stop BSM whenever you want. It also contains "Re-link" button, which will repair links between BSM and Blender in case something goes wrong (you will see if something is wrong if you find "Re-link" in any item of any list).

![Captura de pantalla 2025-04-01 a las 9 28 51](https://github.com/user-attachments/assets/b1bfe3e9-7cf5-4f26-8be9-45da0d4c1a5c)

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

At the right of each item there are some buttons.

- The first one (Link icon) is to know if that scene is linked to another (when you create linked scene). When you select one scene that had been used to create another one, you will see that icon. And the scenes that had been linked with will show "Unlink" icon (you can see it in previous image). That is just information, it does nothing else.
- The second one (Scene icon) will open that scene (like when you switch from one to another on Blender).
- The third one (Cancel icon) will remove that scene, after confirmation.

![Scenes_05](https://github.com/user-attachments/assets/32f3335a-fc45-4817-a040-09df4fc9701e)

At the right of the list you will find buttons to create scenes (in order):

- Create new scene.
- Create new scene with selected scene settings (selected scene, not current scene).
- Create new linked scene with selected scene (selected scene, not current scene).
- Create new full scene from selected scene (selected scene, not current scene).

![Scenes_06](https://github.com/user-attachments/assets/1cee7df3-7cb5-476e-b2f5-c13faf039c9c)

At the bottom you will find "Show Scene Properties" button, which will show all Scenes related properties. Those properties will be for selected scene, not current one. Instead of buttons in the left side (like Blender), they are placed in tabs under "Show Scene Properties".

![Scenes_07](https://github.com/user-attachments/assets/9d08b011-d6c8-44f6-b237-1407522c8409)

Almost everything is interactive with selected scene, but some. "Rigid Body" and "Custom Properties" of Scenes Properties, as well as "Custom Properties" of World Properties will need to switch to selected scene before any change. You will find a button to switch to it if necessary. 

## View Layers panel

![ViewLayers_01](https://github.com/user-attachments/assets/7a0d533b-3b0c-4683-a63d-37a2cc1bfd41)

Here you will see your current view layers, and change whatever you want of them.

![ViewLayers_02](https://github.com/user-attachments/assets/7990755d-26f1-4d3a-8cd6-aa0147f8dc3a)

View Layers items will act like Scene items.

### View Layers Settings

![ViewLayers_03](https://github.com/user-attachments/assets/4a1cedbe-f87c-43f1-b5be-e474bc045789)

At the right of each item there are some buttons.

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

#### NOTE:
When changing View Layers order, the rest of options will be disabled, until you Apply new order or Restore to old order.

![ViewLayers_05](https://github.com/user-attachments/assets/4692cd9d-a41d-44c8-a212-64874a07d19e)

Right down of the list there is "Show View Layer passes" button. Again, this will change passes on selected View Layer, not current one. You can even change passes for a view layer in other scene, by selecting it in Scenes panel.

## Collections panel

![Collections_01](https://github.com/user-attachments/assets/23961c68-08c4-42f9-88b6-c6c236e8ef54)

If "Split Objects" had been used, enable View Layers feature anytime you want by pressing "Create View Layers" button. TLR will create a new View Layer for TLR Background, Foreground and Focus collections. They are already adjusted to "affect" and "holdout" each other.

Otherwise, after pressing "Just use View Layers" button TLR will create a new collection, and a new View Layer duplicating the current one. 

(Note that in this tutorial I've used "Split Objects", if not, "TLR" and "TLR - Split Objects" panels will not be visible.


View Layers settings now are visible, and we can start working with layers. 

First we have "Create View Layer from collection" (or objects) button. If you select a collection or an object (the clouds for example), this option will create a new View Layer with its name.

![Collections_02](https://github.com/user-attachments/assets/d7ab4c15-ccee-44e5-856d-fbaf51c5be86)

Next we have the View Layers list. We can filter TLR layers with "Show only TLR layers" button. All the items have buttons to "Exclude", "Open" and "Remove" ("Open" and "Remove" are only visible if the item is selected).

![TLR_Doc_14](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/7952c929-f055-4424-94f7-868501307008)

### Change View Layers order

"Move up" and "Move down" buttons appear under the list ONLY if "Show only TLR layers" is disabled. With them we can change View Layers order (Note that while changing all other options are gone, they will be back after "Applying" or "Cancel" new order).

![TLR_Doc_15](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/ba0736d2-0f61-43fb-9c00-00d40f843a65)

Depending on the amount of layers, and the project size, it can take a while to finish (over 60 secs in this project and computer).

![TLR_Doc_16](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/0cc1a8b5-9861-450c-9a2c-ad795cb21e9c)

### View Layers workflow

Ok! For those of you that are newbies or with low experience: just do not look or interact with Outliner or Properties panels. 

For the rest: remove or stretch those panels to get rid of the collections, objects, passes, etc. options. We don't need them anymore, and they will mess up your head. Believe me, I've been there for 2 weeks (And I created it!!).

Back to the list... When you select an item, the next options will change accordingly. We can set passes for the selected item, without actually changing the current View Layer. 

![TLR_Doc_17](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/898875b0-8fe7-4338-8b33-6268340eef1e)![TLR_Doc_18](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/e875a14c-93d2-4558-8869-7faeacb9b9e4)

All passes settings are here, so the amount of time and system resources to configure an scene is way better.
 
![TLR_Doc_19](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/10afe290-a2ad-4465-89b5-74520925bd77)

### View Layers collections

"Show View Layer Collections" will present you a collections list (similar to Outliner) that works exactly as Passes: Select an item in View Layers list, and set its collections options.

![TLR_Doc_20](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/b97b6a60-9113-4344-912b-f2c5acd81971)

There are buttons to "Expand all" and "Collapse all" collections with children.

![TLR_Doc_21](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/60fddafb-0d0d-456a-a1a3-e1aa9b402a56)![TLR_Doc_22](https://github.com/OlyDJ/ThreeLayerRendering/assets/22233240/26e19796-3670-4f5d-a0cd-4468205b83a9)

## Create Composition node

Finally we have "Create Composition node" panel. 
There are 2 ways to use this feature:

1. Render at least the first image of the animation.

2. Or (in any project, even a new one) select the first image of an EXR sequence you want to compose.

![TLR_Doc_1 5 1_28](https://github.com/user-attachments/assets/38f47cec-fcf7-4d98-93d6-ed10c2730e98)

### Render first image method

Before starting, make sure "OpenEXR MultiLayer" is set as the output format under Output > Output > File Format in Properties:

![OpenEXR-MultiLayer-Highlight](https://github.com/user-attachments/assets/723b489c-3737-4d05-a9a1-98864737d0d5)

Setting a (lossless) compression codec is recommended, but not required.

Once at least the first frame of an animation is rendered, TLR will detect it and enable the "Create Composition node" button. 
NOTE: Rendered image must have the same layers as your project. And the order is taken from View Layers order.

![TLR_Doc_1 5 1_29](https://github.com/user-attachments/assets/0b39b88e-fd0d-41ea-8dcd-016218f7ade7)

After pressing it, you can select if you want "Light Correction node", "Glare node", "Lens Distortion node", "Tonemap node", "Film Grain node" and/or "Vignette node". Those nodes will be placed at the end, affecting all layers.

![TLR_Doc_28](https://github.com/user-attachments/assets/f3def35a-2a35-442e-b0c3-9b81fbc84064)

Now in Composition Editor you will find a group named as the rendered image.

![TLR_Doc_1 5 1_31](https://github.com/user-attachments/assets/18315cab-0ee6-4bf8-aa68-0298accda499)

All layers and its passes (Diffuse, Glossy, Transmission, including Direct, Indirect and Color) had been mixed to compose the final image. All nodes of each layer are framed, and frames have different colors. Perfect point to start compositing.

![TLR_Doc_1 5 1_32](https://github.com/user-attachments/assets/e6eece33-b989-4d09-9366-6b731c66fdf3)

Effect nodes have some basic settings (there will be more Effect nodes in future releases).

![TLR_Doc_29](https://github.com/user-attachments/assets/f2f07459-4928-47ac-911b-e76bb21e62fa)

TLR will mix all passes (Direct, Indirect and Color) of Diffuse, Glossy and Transmission, as well as Emission and Environment of each layer if they exists.

![TLR_Doc_30](https://github.com/user-attachments/assets/78d3c8c1-709a-44eb-a28a-96b2be2a0866)

### Select EXR image method

On any project, even a new one, select first EXR image of the sequence you want to compose in "Composition Node" panel.

![TLR_Doc_1 5 1_35](https://github.com/user-attachments/assets/80fd8124-5222-4b51-aa65-a090593b7c78)

You can change the order if you want.

![TLR_Doc_1 5 1_36](https://github.com/user-attachments/assets/8331ea81-fef7-41c1-83c0-a9c4fdece63b)

Press "Create Composition node" button, and select if you want "Light Correction node", "Glare node", "Lens Distortion node", "Tonemap node", "Film Grain node" and/or "Vignette node". Those nodes will be placed at the end, affecting all layers.

![TLR_Doc_28](https://github.com/user-attachments/assets/f3def35a-2a35-442e-b0c3-9b81fbc84064)

Now in Composition Editor you will find a group named as the rendered image. All layers and its passes (Diffuse, Glossy, Transmission, Volume, including Direct, Indirect and Color) had been mixed to compose the final image. All nodes of each layer are framed, and frames have different colors. Perfect point to start compositing.

![TLR_Doc_1 5 1_38](https://github.com/user-attachments/assets/82ce38f1-200c-4b4d-927f-babc1ba17e70)

Effect nodes have some basic settings (there will be more Effect nodes in future releases).

![TLR_Doc_29](https://github.com/user-attachments/assets/f2f07459-4928-47ac-911b-e76bb21e62fa)

TLR will mix all passes (Direct, Indirect and Color) of Diffuse, Glossy and Transmission, as well as Emission and Environment of each layer if they exists.

![TLR_Doc_30](https://github.com/user-attachments/assets/55042ada-2c72-45d4-8b13-b44656bc87d1)

Thats all!




