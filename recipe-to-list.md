---
title: From recipe to shopping list
---

[← Nashboard](index.md)

# From recipe to shopping list

One feature, start to finish: a recipe goes in, the shopping list comes out without the things you already have, and
the cooking itself is one clear step at a time. Updated for version <!-- ver -->1.60<!-- /ver -->. The pictures use the
made-up demo house.

![Recipes page](images/recipes.jpg)

## Why recipe sites and cookbooks fall short

A recipe is written for reading, not for cooking. The ingredients sit in one list at the top and the steps sit in another
below, so in the middle of step 4 you scroll back up to find out how much butter "the butter" was. Recipe sites add long
stories and ads between you and the list, and a cookbook does not know what is already in your fridge. Neither one makes
the shopping list for you, and neither one knows that you bought eggs on Tuesday.

Nashboard fixes the three gaps:

1. **Every step carries its own amounts.** Cook mode puts the quantity right into the step ("whisk in the **2 cups**
   flour"), so you never look back at the ingredient list. Short ingredient names get their amount too (1.44): "add the
   oil" becomes "add the **2 tablespoons** oil".
2. **The shopping list subtracts the pantry.** Only what you are missing goes on the list.
3. **It is one place.** The recipe, the meal plan, the pantry and the list are the same app on every screen, so the
   phone in the shop shows what the kitchen tablet just added.

## 1. Bring the recipe in

Recipes live in Mealie, the free self-hosted recipe manager, which Nashboard shows on the **Recipes** page. To add one,
paste a link to any recipe page: the recipe is imported with its photo, ingredients and steps, without the story and the
ads. Search, photos and scaling to the number of servings work on every recipe, and **Dinner tonight** (on Right now and
Home) says when to start cooking a recipe on the meal plan.

**From your phone** (Recipes, under the link box, **From your phone**):

- **Share button.** On the phone, open the recipe in any browser or app, tap **Share** and pick **Home Assistant**. The
  recipe is imported, the phone gets a notice, every open screen shows a short message and the kitchen tablet opens the
  recipe. It needs the recipe inbox helper (`input_text.nashboard_recipe_inbox`) and the automation
  `nashboard_recipe_share` in Home Assistant, which listens for the Home Assistant app's `mobile_app.share` event.
  Why the Home Assistant app and not "Nashboard" in the share list: a web page can only join the phone's share list as an
  installed web app with its own share settings (a Web Share Target). Nashboard runs inside Home Assistant, whose app is the
  installed one, and iPhones don't offer Web Share Targets at all. The Home Assistant app is already in the share list on
  Android and iPhone, so it carries the link.
- **NFC tag.** Copy the recipe link, then tap the phone on a tag by the kitchen screen. The tag opens the importer, and
  **Paste and import** reads the copied link (the browser asks once for the clipboard; once allowed, it imports straight
  away). Write the tag from the same sheet on Android in Chrome (**Write NFC tag**), with any NFC writer app (the link is
  shown), or in the Home Assistant app (Settings, Tags, Add tag, a name with the word "recipe", Write tag): scanning that
  one sends the phone a notice that opens the importer (automation `nashboard_recipe_tag`; needs the dashboard address
  helper set). A tag can't see what is open on the phone, so the link has to be copied first.
- A link to the dashboard with `?recipe=<recipe link>` opens Recipes with the link filled in, ready for **Import**.

## 2. Send it to the shopping list

Tap **Add to shopping list** on the recipe. Before anything is added, Nashboard checks the **Pantry & Fridge** page and
asks **"Use what's in the pantry?"**:

- Every ingredient you already have is listed with what the pantry holds and, when it is known, how soon it expires.
- Those are ticked already. **Add the rest to the list** leaves the ticked ones off, so only what you are missing goes on.
- Untick anything you are short of, or tap **Add everything** to skip the check.
- **Also take the ticked ones off the pantry** keeps the pantry true once you cook.

The items land on the shared **Shopping** list. In the shop, **Start shopping** regroups them by store section in a
walking order (produce first, frozen near the end), and ticking an item shows on every screen at once.

## 3. Cook it, one step at a time

**Cook mode** turns the recipe into a full-screen step-by-step view for the kitchen screen:

- One step at a time, in large type, with the amounts written into the step.
- A row under the step with just that step's ingredients, each with a small picture.
- Swipe or tap to move between steps; a long step shrinks to fit so nothing is cut off.
- The screen stays awake while you cook.
- **Hands free** (button at the top of cook mode): bigger type and buttons, each step read aloud, and a timer offered when
  a step names a time. Where the browser understands speech (Chrome, Edge, Safari), say **"next"**, **"back"**,
  **"repeat"**, **"start timer"**, **"ingredients"**, **"done"** or **"stop listening"**. Other browsers keep the big
  buttons, swipes and reading aloud. Without Home Assistant kitchen timers, a step timer runs on the screen itself and
  beeps when done.

An example step from a made-up white sauce recipe (an illustration of the layout):

> **Step 3 of 7.** Melt **4 tbsp** butter in the pan, then whisk in **2 cups** flour and cook for **2 minutes**.
>
> *Butter · Flour*

## What you need

| Need | Why |
|---|---|
| **Mealie** connected to Home Assistant | Holds the recipes and the meal plan. |
| **A shopping list** in Home Assistant | Where the missing items go. Mealie's own list works too. |
| **The Pantry & Fridge page** with what you keep at home | So the list can leave out what you already have. Without it, everything is added. |

See also [Recipes](pages.md#recipes), [Shopping](pages.md#shopping) and the Pantry & Fridge section on
[All pages](pages.md).
