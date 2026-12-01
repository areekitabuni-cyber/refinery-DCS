# Reformer Gas Compressor / LP Separator — DCS Training Simulator

This static, self-contained training mockup uses a manually traced scalable SVG recreation of the reference screen as its background. Vendor branding is removed. The interface has clickable values, valves, compressors, pumps, fans, level displays, alarm indications and selected command buttons. There is no backend, DCS connection, telemetry, or real equipment control.

## Local use
Open `index.html` in a modern browser. On a phone, rotate to landscape and scroll horizontally. Select any highlighted instrument or equipment to open its faceplate. Apply changes, save locally, or reset to the supplied defaults. Event log records user edits in the session. Browser storage is local to the browser and site.

## GitHub Pages
1. Create a repository. Make it public only if you are authorized to publish the reference image and plant information. Use a private repository/approved internal hosting where required.
2. Upload `index.html` to the root of the repository and commit.
3. In Settings > Pages, select Deploy from a branch, branch `main`, folder `/ (root)`, then Save. GitHub will show the site URL when deployed. Pages access depends on your GitHub plan and repository settings.

## Model boundaries
- All instrument PVs and setpoints can be independently edited. AUTO/MAN is a display mode, not a PID simulation.
- The optional Demo links setting mirrors three illustrative controller-output/valve-position pairs. Associations are inferred from the photo, not verified control narratives. No automatic pressure, temperature, flow or interlock dynamics are implemented.
- Vessel level bars mirror their corresponding simulated level readings; motor commands change simulated equipment state. Compressor running hours increment at real time. The remaining static piping, labels, and historic DCS navigation graphics are for appearance only.
- The vector screen is a manually traced approximation; small shapes and typography can differ from the original. The simulator is not a substitute for an approved operator training simulator, P&ID, operating procedure, or plant engineering review.
