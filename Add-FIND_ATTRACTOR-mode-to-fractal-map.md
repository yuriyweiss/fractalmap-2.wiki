# Proposed mode switch
Add toggle button to UI, switching mode from NORMAL to FIND_ATTRACTOR and vice versa.

## NORMAL user interaction mode
1. On startup initial map state is loaded;
2. When user clicks on canvas, then point coordinates are calculated and displayed;
3. When user doubleclicks on canvas, then area is re-positioned with clicked point as a center. Map squares are reloaded. Map objects are reloaded;
4. User can zoom-in and zoom-out with buttons "Zoom in" and "Zoom out". Map squares are reloaded. Map objects are reloaded.

## FIND_ATTRACTOR user interaction mode
1. On startup initial map state is loaded;
2. When user clicks on canvas, then point coordinates are calculated and displayed;
3. When user doubleclicks on canvas, then findAttractor request is sent to server. Attractor calculation starts and new object may be added to DB. Canvas is cleared. Map squares are redrawn from previous load result. Map objects are reloaded;
4. Navigation is disabled (area re-positioning, zoom-in, zoom-out).

# Attractor calculation
Attractor calculation can find new attractor point. Such point must be saved to text_object table. Success result should be displayed in status line.

When calculated point is already saved to database (user clicked in area, where calculation was already performed), then duplicate info should be displayed in status line.

Attractor calculation may be started at incorrect point, then calculation can give no attractor. Error result should be displayed in status line.

