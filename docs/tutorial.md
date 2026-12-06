# Tutorial: your first character

[日本語](tutorial.ja.md) · [한국어](tutorial.ko.md) · [简体中文](tutorial.zh-CN.md) · [README](../README.md)

This walks through one character, from a single picture to an exported VRM file. If you have not set things up yet (Node.js, Blender, your agent and the Tripo Studio MCP), first read the [README](../README.md#what-you-need) and the setup guide for your agent ([Claude Code](setup-claude.md) / [Codex](setup-codex.md)).

The screenshots show sample characters; yours will look different.

## 0. Start the app

Double-click `start-windows.cmd` (Windows) or `start-mac.command` (macOS) in the kit folder, and the app opens in your browser. Keep the window that opens with it until you are done.

The first time, the app asks which agent you use and, for Claude, how images are made. Choose and click **Start**. The language switch at the top right offers 日本語, English, 한국어 and 简体中文.

![The first-launch question: choose Claude or Codex](images/en/first-launch.jpg)

## 1. Create a character

Click **New** at the top right of the home screen. A new character is created and its **Source** step opens.

The selected character stands on the display stand in the middle of the home screen. As the work goes on, it grows from an acrylic stand of the picture into a 3D model and then a moving character. The card's "…" menu lets you rename, change the thumbnail, duplicate or delete.

![The home screen: a character on the stand, the list of characters on the right](images/en/home.jpg)

## 2. Source: load the picture

Click the middle of the screen or drag a picture onto it (PNG, JPEG or WebP). It works best when the picture shows the whole body, only one character, with limbs and hair not covering the body much, on a plain background.

In **Features to keep** on the right, write what matters in the picture (for example "the eyes have different colours"). The images will keep it.

![The source step: the picture on the left, the features to keep on the right](images/en/source.jpg)

When you are ready, click **Request the images** at the bottom right.

## 3. Ask the agent

A request button opens a confirmation dialog that shows the next step and, in one line, what will happen. Open **View or edit the request** to read the request text or add to it.

![The request dialog with the request text open](images/en/request.jpg)

Click **Copy the request**, paste it into the Claude Code or Codex chat, and send it. The command in the request runs in the kit folder, so have the kit folder open in your agent.

When the agent starts, the app shows **Waiting for the agent** and locks. The right side lists the work steps with the current one, and the bottom shows the progress. When it is done, "Done" appears and the next step opens.

![The agent at work: the work steps on the right](images/en/working.jpg)

- To stop, click **Stop the work**. The step goes back to before the request (it cannot resume midway). Stop the work in the agent chat as well.
- If the work fails, the reason is shown and the character stays on its step. Read the reason and ask again.
- One character can be worked on at a time.

## 4. Images: check the 8 views

The agent draws the head (with hair) and the body (in a T-pose) from the front, left, right and back: 8 images in all.

Click an image to see it large and mark it. The tools at the top are select, pen, circle, arrow, comment, erase and the mark colour. **Side by side with the source** compares it with your picture. Each mark adds a numbered field on the right: write what to fix there. To have one image redrawn from scratch, click **Redo the whole image**.

![An image with marks, and the fixes written on the right](images/en/image-marks.jpg)

- If something needs fixing, click **Request the fixes**. Only the marked images are redrawn (all 8 images in one request).
- If the 8 images are fine, click **Request the meshes** (with no marks left).

## 5. Mesh check: check the meshes

The agent makes one head and one body in 3D with Tripo.

Watch the slowly turning models for holes or missing parts. At the top right you can show the wireframe or enlarge the view. The right side shows the model's numbers (vertices, triangles, materials).

![The mesh check step: the head and body side by side](images/en/candidates.jpg)

- To make only the head or the body again, click **Remake the head** or **Remake the body**.
- If they are fine, click **Use this pair**. The agent splits, unwraps, textures and assembles them.

## 6. Proportions: fit the size and position

The assembled model appears in three views: free, front and side. Click the head or the body to select it, then move and scale it with the arrow, sphere and ring handles. The right side shows the height, inseam, shoulder width and head height; **Numbers** lets you type values. You can also overlay the three views of the character and adjust their opacity and position to compare. The small window at the bottom left shows your picture.

When it looks right, click **Request rigging**. The agent adds the bones and sets up the weights and the swaying parts (hair and clothes).

## 7. Rigging: check the bones and swaying parts

The rigged model appears. Switch **Standard bones** and **Swaying parts** on and off. With the sliders on the right, move the arms, elbows, knees, body twist and head tilt to see how they bend. **Check the swaying parts** shows the hair and clothes swaying.

![The rigging step with the bones and swaying parts shown](images/en/rig.jpg)

If it is fine, click **Request expressions**. The agent makes the expressions, puts them on the body and finishes a review VRM.

## 8. Expressions: check the faces

Pick an expression from the list on the left and the view moves to the face. On the right, change the strength, play the mouth shapes (A, I, U, E, O) through, or let the character blink now and then.

![The expressions step: the list of expressions on the left, strength and mouth shapes on the right](images/en/expressions.jpg)

- If they are fine, click **Go on to the test drive** (this one moves on right away, without the agent).
- To change something, write it in **What to change** on the right and click **Redo the expressions**.

## 9. Test: try it out and finish

Pick a motion on the left (Walk, Idle, Stand still) and the character moves. **Add a motion** loads a VRMA file so you can try your own motions (added motions work with every character). **Body** and **Face** at the top switch the camera.

In **Model info** on the right, enter the name, and under **More** the author, version, contact and usage terms. A VRM cannot be exported while the author is empty.

![The test step with the walking motion](images/en/review.jpg)

If everything is fine, click **Mark as finished**.

## 10. Finished: export the VRM

A finished character opens in **Preview**, where you can combine motions and expressions. **Export VRM** at the bottom right saves the VRM file (VRM 1.0). You can also export from the card's "…" menu on the home screen.

![The preview of a finished character](images/en/preview.jpg)

To change it later, switch to **Request** at the top. Choose what kind of change (colours and patterns, small shape fixes, swaying parts, expressions, something else), write the request, and click **Copy the request**. A picture of the current view can be attached.

![The free request: choose the kind of change and write it](images/en/free-request.jpg)

To redo a step, click **Remake…** and choose the step to restart from, and whether to turn this character back or remake a copy.

## Looking back at finished steps

Click a finished step in the step bar to look at that step again ("Looking back" is shown). **Back to the current step** returns.

## Settings and storage

The gear at the top right of the home screen opens the settings: language and theme, agent and how images are made, where characters are kept (**Open**), and **Import a kit** (bringing in a 1.1.x `.charakit`).

![The settings](images/en/settings.jpg)

Characters are saved automatically, in `%APPDATA%\Charakuru\characters` on Windows and `~/Library/Application Support/Charakuru/characters` on macOS.

If something does not work, see [Notes](../README.md#notes) in the README.
