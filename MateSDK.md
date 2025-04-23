# MateSDK – Mod & Model Toolkit for MateEngine

**MateSDK** is a tool that helps modders and model makers create and export their own mods and models for MateEngine.  
It is also focused on allowing modders to customize MateEngine without the need for [[BepInEx](https://github.com/BepInEx/BepInEx)](https://github.com/BepInEx/BepInEx).

In this thread, we’ll go over a few common scenarios and how you can use **MateSDK components** to create your own mods.

![image](https://github.com/user-attachments/assets/1124f01b-7157-4369-811a-ce2100f31323)

---

## ME Mod Components

As of **MateSDK 1.X**, we offer three components:

- `MERemover`
- `MEManipulator`
- `MEClothes`

---

### MERemover

![image](https://github.com/user-attachments/assets/c8d449a0-b8f6-45bb-a0a8-49c7ac478096)

The `MERemover` component is used to **remove systems or features from MateEngine**.

**Example:**  
Create a new GameObject and name it something like `Shadow Remover`.  
Find the GameObject in MateEngine responsible for shadows and drag it into one of the `MERemover` fields.

If you now export this GameObject as a mod and load it into MateEngine, the shadow system will be gone.  
This is useful when you want to disable specific built-in systems or features.

---

### MEManipulator

![image](https://github.com/user-attachments/assets/2009abc6-1839-43f4-abbb-9bf306f0d12c)

The `MEManipulator` is used to **override or modify the behavior of avatar controllers**.

For example, `AvatarAnimatorController.cs` is responsible for controlling drag, dance, idle behavior, and animation transitions.  
You can override its logic using this component.

**Steps:**

1. Create a GameObject and name it `AvatarAnimatorManipulator`.
2. Add the `MEManipulator` component to it.
3. Create a child GameObject and name it `ManipulatorObject`.

![image](https://github.com/user-attachments/assets/f65c9974-5bb8-4bb3-bad9-86512704a3dd)

4. On `ManipulatorObject`, add your modified version of `AvatarAnimatorController.cs`.  
   (Tip: Copy it from the `VRMModel` under `Model/VRMModel` in the scene.)

![image](https://github.com/user-attachments/assets/125478d8-7efe-42ad-bf12-ee54c453c203)

5. Adjust the component settings as you like.
6. Make sure to link the child `ManipulatorObject` to the `MEManipulator`.

![image](https://github.com/user-attachments/assets/68e3984b-ee4b-4e0c-aeaf-d1d6a4e2c441)

Once done, export your mod — it will now apply your modified values at runtime.

---

### MEClothes

The `MEClothes` component works similarly to VRChat’s Expressions Menu.

You can assign **up to 8 GameObjects** to be toggleable via the in-game UI, which appears when pressing `TAB`.  
This is ideal for clothes, accessories, or other visuals.

You can also define **1 tag** to group items and control exclusivity.

**Example:**  
If your model has two complete outfits, assign each to a separate toggle but give them the same tag.

When you activate Outfit B, Outfit A will automatically be disabled — perfect for seamless outfit switching.

![image](https://github.com/user-attachments/assets/e713990d-ea6b-4c42-91c7-299b2dd08dc8)

Without using tags, the toggles will still work — but nothing will be disabled automatically.

---

## All Other Components

You can use **any Unity component** and **any prefab** in your mods or avatar setups —  
**except for external C# scripts**, which are blocked for security reasons.