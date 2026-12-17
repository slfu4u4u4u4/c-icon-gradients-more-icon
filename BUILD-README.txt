ICON GRADIENTS + MORE ICONS — PATCHED SOURCE

What this patch changes:
- Re-enables More Icons previews in Icon Gradients' selector/editor UI.
- Refreshes the gradient overlay after More Icons changes a PlayerObject frame,
  including when the icon type remains the same.
- Declares More Icons >= 3.0.2 as a dependency for its API header.

This ZIP contains SOURCE CODE, not an installable .geode file. It has not been
compiled or tested in Geometry Dash in this environment.

To build without installing C++ tools on your PC:
1. Create a GitHub repository and upload the CONTENTS of this folder.
2. Commit the files to the main branch.
3. Open the repository's Actions tab.
4. Choose "Build Icon Gradients + More Icons (Windows)" and run the workflow.
5. If the run succeeds, download the artifact named
   "Icon-Gradients-More-Icons-Windows". It should contain the .geode file.

Important:
- Back up the original Icon Gradients mod before testing.
- This build uses the original mod ID (zilko.icon_gradients), so it replaces
  the original mod rather than installing alongside it.
- Keep More Icons installed. If the build fails, share the full Actions log.
