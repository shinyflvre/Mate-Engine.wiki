How to Create a Dance Mod

Creating a Dance Mod for the **Dance Player** is simple once you have **MateSDK** set up.  
If you haven’t done that yet, follow this guide first:  
[Setup MateSDK (Required for Mods and ME Models)](https://github.com/shinyflvre/Mate-Engine/wiki/Setup-MateSDK-\(Required-for-Mods-ME-Models\))


---

### Step 1: Locate the Example Mod

Once MateSDK is fully set up, you’ll see something like this:

<img width="705" height="335" alt="image" src="https://github.com/user-attachments/assets/ab26c6b7-2b93-4b71-ad92-7e61f4d45b20" />

In the **Hierarchy** on the left, find the category named **ME Modding**.

<img width="359" height="64" alt="image" src="https://github.com/user-attachments/assets/59df5fdc-e0aa-4639-a89c-a4d70bd0c05a" />

---

### Step 2: Open the Example Mod

Click on **DANCE_MOD_EXAMPLE**.
In the **Inspector**, you’ll see the example component **ME Dance Mod Creator (Script)**.
Enable both the GameObject and the component by clicking their checkboxes.

<img width="428" height="380" alt="image" src="https://github.com/user-attachments/assets/244fc044-0203-4a1a-ad85-371b6359b223" />

---

### Step 3: Add Your Song and Animation

In the **Song** field, add your desired audio clip.
In the **Dance Clip** field, add your animation clip.
Fill in **Song Name**, **Song Author**, and **MMD Author** if you converted a VMD file to FBX.

If you don’t know what an animation clip is, you should learn Unity animation basics first.
This tutorial only covers **mod creation**, not animation creation.

---

### Step 4: Prepare the Export

When your mod is ready, open the top menu bar and select **MateEngine SDK X.X → Dance Exporter**.

---

### Step 5: Configure the Export

Drag your completed **Dance Mod** object into the exporter window.
Enter a unique **Mod Name** and your **Author Name**.
Make sure you have renamed the `DANCE_MOD_EXAMPLE` object to a unique name and not left it as default.

<img width="419" height="417" alt="image" src="https://github.com/user-attachments/assets/1022bbd5-b332-43a7-a30a-29f446272e7c" />

---

### Step 6: Export the Mod

Click **Export Dance Mod**.
MateSDK will build the mod automatically and open a File Explorer window showing where it’s saved.

---

### Step 7: Import to MateEngine

You can now import your dance mod through the **Mod Menu** in MateEngine or upload it to the **Steam Workshop**.