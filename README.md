# Blk 74A Reno Planner

An in-browser renovation planner for the HDB **4-Room Type 2** unit **#25-509** at **Blk 74A, Tanglin Halt Cascadia**. The plan is drawn to scale (in mm) from the HDB floor plan: 89 m², which is 86 m² of internal floor area plus the A/C ledge.

It's a single `index.html` file with no build step. Open it in a browser to use it.

**Accuracy.** The walls were checked by overlaying them on HDB's Blk 74A floor plan for storeys 16 to 47 (the plan that covers level 25), at the plan's own scale bar. Every wall face in the model is compared line by line with the brochure's vector drawing, and the other way round, so a wall the brochure has and the model lacks is also caught. The December 2026 audit (below) found and fixed three errors; all wall faces now match to within about 15 mm. The Main Bedroom is L-shaped, with a small lobby in front of its en-suite (Bath / WC 1) and its door on the far side of that lobby, as on HDB's plan.

**Room size audit (December 2026).** Each room was measured straight from the brochure, independently of the model: the brochure's own wall lines were redrawn (no arcs, dashed lines or text), every doorway was closed at both wall faces, and each room was flood-filled from its label. The brochure's unit outline measures 89.29 m² against HDB's stated 89 m² (86 m² internal plus the A/C ledge), which confirms the drawing scale. The audit fixed:
- the corridor wall of Bedrooms 2 and 3 and the Main Bedroom's nook, which was 31 mm too far into the corridor (faces at 3,298 and 3,405 mm on the brochure);
- a 75 mm lining along the east side of Bath 2, drawn on the brochure but missing from the model, which made Bath 2 0.13 m² too big;
- seven doors, now placed from their frames and swing arcs (the Main Bedroom door was 99 mm out, the yard door 93 mm too wide, and the entrance is a double door, not a 1,000 mm single leaf).

| Room | Brochure (measured) | Model |
|---|---|---|
| Main Bedroom (with its lobby) | 13.44 m² | 13.46 m² |
| Bedroom 2 | 8.61 m² | 8.62 m² |
| Bedroom 3 | 8.95 m² | 8.97 m² |
| Bath / WC 1 | 3.98 m² | 3.99 m² |
| Bath / WC 2 | 3.28 m² | 3.29 m² |
| Household Shelter | 2.88 m² | 2.90 m² |
| Service Yard | 2.915 m² (1,313 × 2,220 mm) | 2.92 m² |
| Living / Dining + Kitchen (open to each other) | 32.41 m² | 32.66 m² |

Differences of about 0.02 m² are the thickness of the drawn lines. The model's living and kitchen figure is 32.46 m², 0.05 m² over the brochure's, once the foyer cupboard is counted (see Service yard and foyer). 
**Service yard and foyer.** The brochure draws:
- the yard door with the same folded-V mark as the bathroom doors, so it is a glazed aluminium bi-fold ("Service Yard: aluminium framed door with glass");
- the pieces of the kitchen/yard wall either side of it with glazing lines, so they are fixed glass panels;
- the yard's outer wall as a thin line with no glazing, with the drying rack just outside it. The model shows it as a parapet with the space above open, so the rack can be reached. The brochure gives no height; the 1,000 mm parapet is an assumption, marked as one in the app;
- a small enclosure in the foyer against the shelter wall, 256 × 801 mm overall, with door jambs at both ends. The model shows it as a closed cupboard. The brochure doesn't say what it holds; it is probably the electrical distribution board.

Other sites may list smaller figures for the Main Bedroom and Living / Dining because they leave out the bedroom's lobby and the corridor to the bedrooms; here those count as part of the room they open into.

## How it works

On your first visit, choose **Start with my empty flat** or **Explore an example layout**. You can switch later with File → Reset.


The 3D model fills the screen, and the controls float on top of it so they don't crowd the model:

- **Top bar.** Everything sits in one strip:
  - the design option, with the **Plan / 3D / Walk** modes next to it;
  - a **View** menu;
  - a live **floor-area readout**;
  - **Before / After**;
  - undo and redo, and the File menu.
- **View menu.** All view settings are in one menu instead of a row of buttons:
  - how walls are shown (**Auto** cut-away, **Full** or **Low**) and room names;
  - time of day and the Sun study;
  - the **Layout / Hacking / Electrical** layer;
  - doors open or closed;
  - in Walk mode, the room to jump to, first or third person, and the character.
- **Live floor area.** The top bar always shows the total area (958 sq ft) and how much floor is free of furniture, in square feet or m². Click it for the breakdown:
  - every room, measured exactly to the inside face of its walls (door thresholds belong to no room), with a bar showing how much of it is furnished;
  - walls and columns, and the A/C ledge.

  These lines add up to HDB's total. Room areas everywhere in the app use the same units.
- **Smooth view changes.** Switching between Estate, Plan, 3D and Walk fades the new view in. This is off when the device is set to reduce motion. Areas and other figures use tabular numerals, so digits line up.
- **Automatic cut-away.** Walls on the camera's side of the flat drop to low stubs, the way life-sim games do it, so you can always see into the room you're looking at. The 3D view opens fitted to the screen, with the whole flat visible between the controls. In Walk mode, only walls between the camera and your figure are cut, and furniture near the camera or in the line of sight turns see-through. In small rooms like the bathrooms, the camera looks down more steeply. **Go to** a room places you on free floor, with the camera where nothing tall is in the way.
- **Plan inset (bottom right).** A live floor plan with your position and view cone. Its buttons appear when you hover over it; scroll or pinch to zoom it. Click a room on it to go there, or press **Tab** to swap the plan and the 3D view. On phones it folds away in the 3D overview, so the flat gets the whole screen, and comes back for walking and plan view.
- **Tool rail (left).** Furnish, Finishes, Walls, Measure and Checks. Each tool opens one panel, and only that panel.
- **Selection bar (bottom).** A single row with the selected thing's name and its actions. Size and colour appear in a small card above it.
- **Click to place.** Click an item in the catalogue and it follows your cursor. Press **R** to rotate it, click to drop it, or press **Esc** to cancel. On touch screens the item is added in the room you're looking at.
- **Hints.** Instructions show when you need them. Tips are one line and show only the first time you use each mode.
- **Tidy selection.** When you walk into another room, the item you had selected is deselected. Its size and colour card opens only when you ask for it, and closes when you switch modes.

## Features

- **Estate.** The app opens here (add `?start=flat` to the address to start in your flat). The **Estate** button (first in the mode switch) opens Tanglin Halt Cascadia in 3D: all four blocks at their real heights (74A and 75A are 47 storeys, 74B and 75B are 25), the carpark with its roof garden, the Rail Corridor, the proposed park, and the roads and MRT line around it. Positions are measured from the site plan and location map in HDB's brochure. #25-509 glows orange, and you can still see it through other blocks.
  - **Sun.** The sun moves along its real path for the month and hour you choose and casts shadows across the estate. The card says which of your windows get direct sun and which block is shading them.
  - **Surroundings to 2 km.** Buildings (with heights where known), roads, parks and rail come from OpenStreetMap and are lined up with the brochure's site plan to within about 5 m.
  - **MRT.** Every line is drawn in its own colour: on the viaduct where it runs above ground, as a soft band where it runs underground. Elevated East West Line stations, including **Commonwealth EW20**, are built as platforms with a roof.
  - **Commute.** Routes to work at DSTA (Defence Technology Tower A, 1 Depot Rd) and the Great Eastern Centre (1 Pickering St). Each destination offers bus, MRT and drive options, with every leg drawn in 3D and listed step by step. Routes follow real footpaths, one-way streets, MRT track and bus routes from OpenStreetMap. Times are estimates: walking at 4.8 km/h, about 3 min waiting for a train and 6 min for a bus, and driving without traffic. Use **Check live times in Google Maps** for live times.
  - **Walking times.** The card shows how far the MRT, market and supermarket are on foot (6, 3 and 6 min from Blk 74A). These are worked out along real footpaths and crossings, not straight lines.
  - **Nearby.** About 35 landmarks at their real positions from OpenStreetMap: the MRT station, bus stops (with stop numbers), markets, supermarkets, schools, clinics, community centres and parks. They are sorted by walking time, their buildings are tinted by type, and each has a pin. Tap one to see the walking route on the map. A note gives the distance to the nearest noise sources: the MRT viaduct (about 260 m) and Commonwealth Ave (about 260 m).
  - **Detailed estate.** Within about 2 km, HDB blocks have open void decks, roof parapets, lift motor rooms and water tanks, and come in soft HDB pastels. Within about 650 m, block faces have real depth: a ledge at every storey and fins between window bays, lined up with the painted windows. Within about 280 m they also have air-con ledges with condensers. Tanglin Halt Cascadia's own blocks have protruding terracotta fins. Landed houses have pitched terracotta roofs. Parks, woods, school fields, running tracks, courts, swimming pools, playgrounds, carparks, canals and drains are drawn from OpenStreetMap. So are about 3,000 footpaths (park connectors in red), covered linkways with roofs on posts, bus shelters at every mapped stop and about 13,000 trees in parks and woods. Trees come in five shapes in a Singapore-like mix: wide rain trees, round-crowned shade trees, tall narrow trees, palms and shrubs, each darker underneath. Data beyond 2.3 km is trimmed to keep the download small (about 250 KB compressed).
  - **Streets that move.** Cars and buses drive on the main roads, keeping left as in Singapore. They follow the road network from one road to the next, queue behind each other and stop for red lights. East West Line trains run along the viaduct. The traffic lights and crossings are at their real positions from OpenStreetMap (about 90 signalled junctions and 380 crossings). The scene also has lane markings, yellow kerb lines, stop lines, zebra crossings, grass verges, footpaths, street lamps and about 7,000 street trees. The traffic pauses when the tab is hidden, animates less often on slow devices, and doesn't move at all if the device is set to reduce motion.
  - **Building info.** Hover over any building (tap on a touch screen) to highlight it and see its name or block number, number of floors, the year it was finished, and how far it is from your flat. The estate's own blocks show their floors and number of units.
  - **See the view from my living room.** This puts you at your living-room window on the 25th floor. Drag to look around. The card says what's straight ahead and how far away it is: for #25-509, looking NNW, the corner of Blk 75A is about 20 m away, which matches the site plan.
- **Theme.** The app is light by default. **View › Theme** switches to Dark, or to Device to follow your phone or computer.
- **Furnish it for me.** An empty flat shows a **Furnish it for me** button that adds the example layout in one go. Undo takes it back, and **File › Reset** always returns the bare flat. The example layout passes every layout check: no blocked doors or doorways, no overlaps, and walkways of at least 600 mm, and room behind every desk chair. In both bathrooms the toilet, basin and shower sit where HDB's own **Layout Ideas** page in the brochure draws them (the 4-room plan "with suggested furniture layout", mirrored for #25-509, measured to about ±50 mm).
- **Styles.** In 3D, a bar along the bottom restyles the whole flat in one click: **Example**, **Minimal**, **Japandi**, **Mid-century** or **Bold colour**. Each sets fabric colours (sofa, accent chair, beds), timber and carpentry colours, wall paint and flooring for the bedrooms and living room, and hangs matching art above the sofa and the main bed. Your layout stays where it is, bathrooms and kitchen tiles are left alone, and one Undo takes the whole style back. On an empty flat it furnishes the example layout first. The idea comes from OpenAI's ["Redesign your home"](https://www.youtube.com/watch?v=bhfZ-GUJEI4) demo; the palettes and code are our own.
- **Wall art.** The catalogue has an **Art** section: portrait and landscape prints, a large canvas and a pair of small prints. Choose one of five abstract prints drawn by the app, or **Your photo** to hang a picture of your own artwork (it is shrunk to 640 px and kept on this device only). Pick a frame (black, white, oak or walnut) and the centre height; the panel gives the usual eye level and how far to keep a frame above a sofa or bed.
- **Wi-Fi coverage.** **View › Layer › Wi-Fi** colours the floor by estimated signal strength (Excellent, Good, Fair, Weak) on the plan and in 3D, with a per-room table and a 2.4 GHz / 5 GHz switch. Place a **Wi-Fi router** and **mesh nodes** from Furnish › Electrical; with no router yet, the panel offers one beside the foyer cupboard, because most new BTO flats have the fibre termination point in the DB box by the entrance ([Singtel](https://www.singtel.com/personal/singtel-blog/wifi-router-placement-4-room-bto)). Check yours at key collection. **Find the best spot for a mesh node** tries positions about every 450 mm and rings the one that best lifts the worst-covered bedrooms and living room. HDB provides a data point in each room ([MyNiceHome](https://www.mynicehome.gov.sg/?p=30905)), so a cabled access point is noted as an option.
  - *How it is estimated:* free-space loss over the straight line from each router, plus one loss per wall crossed (a COST 231 multi-wall model). Losses per wall, at 2.4 / 5 GHz: lightweight partition 5 / 8 dB, tiled bathroom wall 9 / 16 dB, structural and external concrete 23 / 34 dB, household shelter walls 30 / 45 dB. These are mid-range published figures, which vary a lot between sources ([Keenetic](https://help.keenetic.com/hc/en-us/articles/213968869), [Interline](https://interline.pl/Information-and-Tips/Building-Materials-and-Wi-Fi-Signal-Loss-2.4-GHz-and-5-GHz)). Router power is 20 dBm at 2.4 GHz and 23 dBm at 5 GHz, the IMDA limits for home Wi-Fi. Doors are treated as open; furniture, people and neighbours' networks are ignored. It is a planning guide, not a measurement: check with a Wi-Fi app once you move in.
- **Furnish.** The **Catalogue** tab is a compact list grouped by room, with search and sizes as width × depth × height in cm. **In this flat** lists what's placed in each room: tap a row to select that piece, or **Furnish this room** to fill an empty room with the example furniture.
- **Inspector.** On a computer, selecting a piece of furniture opens a panel on the right. It has exact width, depth and height, rotation, a diagram of the space around the piece (red under 600 mm, amber under 800 mm), colours, and **Swap for** a similar item in the same spot.
- **Realistic plan.** The 2D plan is rendered top-down from the 3D model, with real materials, furniture and soft shadows. Door leaves and swing arcs are drawn over the render. Wall cabinets and the cooker hood sit above the cut, as on an architect's plan: the hob, sink and worktop show beneath them, and wall cabinets are outlined dashed. **View › Plan › Drawing** brings back the line drawing.
- **Design options.** Click the house name at the top left to keep several complete versions of the flat (Option A, B, C…). Each has its own layout and finishes. You can duplicate, rename or delete them, and **Compare** them side by side.
- **Before / After.** One switch (or the **B** key) flips between the flat as handed over and your design. The Before view is read-only and is highlighted while it's on.
- **Electrical layout.** Electrical symbols stay off the plan until you choose the **Electrical** layer, switch them on in View, or add an electrical item. Place ceiling lights, downlights, pendants, fans, power points, data points, switches and aircon units. They show as standard symbols on the plan and appear in 3D.
- **Floors as HDB hands them over.** "As handed over" follows the brochure: glazed porcelain tiles in the kitchen, service yard, bathrooms and household shelter, and a bare screed in the living room and bedrooms. If you took HDB's optional floor finishes, pick **HDB option: polished porcelain tiles** (living / dining only) or **HDB option: vinyl strip flooring** (bedrooms only). The brochure doesn't give the tile size, so 600 × 600 is shown.
- **Ceilings.** Choose no false ceiling, a flat false ceiling, or cove lighting (an L-box: a closed box against the wall with a narrow lit trough and upstand lip at its inner edge) per room. Ceilings, lights and fans show in Walk mode, and cove lighting glows at sunset and at night.
- **Saving images.** Plan and 3D images download directly on the web. Inside the claude.ai viewer, which blocks direct downloads, the viewer asks you to confirm each file instead.
- **Export pack.** **File → Open export pack** builds printable A4 pages: the floor plan with dimensions and electrical symbols, 3D views, a room schedule, and electrical and carpentry schedules. Print or save it as PDF, or download the plan and 3D views as images.
- **Walk mode built for comfort.**
  - A third-person, over-the-shoulder camera follows a see-through figure. First person is one tap away.
  - On a phone held upright, both cameras widen their view so the room shows around the figure, and they adjust when you turn the phone.
  - The follow camera stays inside the room, as in a game: it stops short of walls instead of passing through them, rises to look down over the figure when backed into a corner, and stays below the ceiling, so you never see the outside or other rooms' ceilings through a cut wall. Walk starts in the living room facing the window, with the entrance passage behind you.
  - Movement eases in and out, and you stop at walls, closed doors and furniture.
  - Click or tap the floor to walk there.
  - Use the "You're in" chip to jump to any room with a quick fade.
  - You can open doors, and select, move and add furniture, while walking.
- **Real sunlight (Sun study).** Uses the block's orientation from the HDB site plan: the bedrooms face about 333°, north-north-west.
  - Pick a month and time to see where the sun is and which windows get direct sun.
  - See how many afternoon hours of sun each room gets, how many hours of direct sun each room gets over the whole day, and a bar for each month showing how much sun the flat gets through the year (tap a month to switch to it). Shadows from the neighbouring blocks are counted.
  - Day, Golden hour (5:45 pm, low warm sun), Sunset and Night are real times. The plan inset shows north.
  - **View › Sunlight** on the floor plan draws the patch of sun each window throws on the floor at that moment: the window opening projected from its sill and head height along the real sun direction, clipped to the room. Windows in a neighbouring block's shadow are dashed grey, and a sun marker shows its bearing and height. On phones the sun controls shrink to a bar under the plan, so the sunlit floor stays in view.
  - The view outside the windows is drawn from level 25. It shows through the windows in the 3D overview and in Walk mode, in first or third person. The neighbouring blocks have the same facade as the Estate view, with real depth (slab ledges, fins, air-con ledges and condensers); some blinds are drawn, and at night a random mix of windows is lit.
- **Neighbouring blocks.** Blocks 74A (its other wings), 74B, 75A and 75B are modelled from the site plan at their planned heights. The sun study says which windows they put in shadow, and the blocks are visible through your windows when walking.
- **Windows.** Every window is measured from the brochure's vector plan, with the type from its legend ("W1 – three quarter height window"; unlabelled windows are standard height):
  - one W1 each in the main bedroom (2.12 m, starting 0.67 m from the corner column), bedrooms 2 and 3 (1.30 m and 1.31 m) and the living room front (2.42 m), sill 550 mm, head 2,250 mm;
  - a standard window (sill 1,000 mm) in Bath 1;
  - a high window (sill 1,500 mm) in Bath 2, drawn dashed on the plan (above the cutting height).

  The main bedroom's west wall (450 mm) and the living room's east wall have no windows. The east wall is the party wall with unit 511. Sill heights come from HDB: a W1 sits on an "approx. 550mm high parapet wall" ([HDB Teban Heights brochure, Oct 2025, window legend](https://assets.hdb.gov.sg/residential/buying-a-flat/finding-a-flat/sales-brochure/25OCTBTO_pdf_selection/teban_heights.pdf)), and HDB requires window sills of at least 1,000 mm above the finished floor for standard windows. The Tanglin Halt Cascadia brochure gives no head heights, so 2,100 mm and 2,250 mm are typical values, not measured ones.

  In 3D they have dark aluminium frames with tinted glass, mullions about every 0.7 m, a top-hung transom and, on the W1 windows, a fixed lower panel, so a W1 reads as a 3 × 3 grid. The neighbouring blocks and sky show through them in every 3D view, not only in Walk. In the 3D overview they are drawn only through the glass (a stencil mask), so the flat still sits on a clean stage. Bathrooms get no curtains.

  The ceiling is 2,600 mm, in line with the 2,575–2,600 mm that [MyNiceHome, HDB's renovation site](https://mynicehome.gov.sg/?p=30905), gives for BTO flats; your brochure does not state it, so check it on site.
- **Clothes drying rack.** Traced from the brochure plan: two brackets 481 mm deep on the outside of the service yard wall, carrying four poles 1,772 mm long. It is on the plan and in 3D. The brochure gives no mounting height, so 2,000 mm is assumed.
- **Rendering.** The 3D overview shows the flat as a cut-away model: warm plaster wall tops (the **Walls** tool and **Hacking** layer still colour them by structure), a soft studio backdrop with only the building's soft shadow on it, softer shadow edges, and a lighter common corridor.
- **Doors.** Each door's position and width come from its frame lines or swing arc on the brochure plan: bedroom doors 907–908 mm, Bath 1 811 mm, Bath 2 907 mm, service yard 907 mm, household shelter 763 mm, and the entrance a double door (an 880 mm leaf that opens and a 290 mm fixed side leaf, 1,174 mm between frames), with a matching fixed panel on the gate. Every door has its hardware in 3D: a brushed-steel lever on a round rose on both faces at 1,000 mm, a deadbolt above the entrance lever, and a slim pull bar on each bathroom bi-fold. Bedroom doors swing. Both bathrooms have bi-fold doors, as in the brochure ("Bathroom/ WC: laminated UPVC folding door"), drawn as a folded V on the plan. The service yard door is aluminium-framed glass and the household shelter door is metal, as the brochure specifies. Every doorway has jambs and a header the full depth of the wall, so there are no slits beside the frames. The entrance has the brochure's metal gate ("Entrance: laminated timber door and metal gate") on the corridor side of the wall: a steel frame with vertical bars, a kick plate and a lock box. It swings out into the alcove and opens and closes with the main door, and in Walk you can't pass through it; on the plan it is the dotted leaf outside the door. Bedroom doors and the bathroom folding doors are HDB optional components, so the Walls panel has a switch to leave them out: the openings stay, the leaves and swings go, and the layout check still keeps each opening clear.
- **Share by link.** **File → Share a link** creates a short link to the exact design, using the system share sheet on phones. Opening it adds the design as a new option.
- **Character.** Walk as a man (177 cm) or a woman (170 cm). Both heights can be edited, and first person uses that person's eye level. The figure is modelled with a shaped torso, tapered legs, arms that swing as you walk, shoes and hair, and is scaled to the chosen height.
- **Bare house.** The flat as handed over, with no furniture and nothing changed, is always available. Use File → Reset to bare house, the pinned row in Versions & history, or a new "Bare house" design option. All of these can be undone.
- **Controls on every page.** The **Controls** button (bottom left; top right with a hand icon on phones) lists how to move around on the page you're on: Estate, Plan, 3D or Walk. On a computer it opens expanded and stays open until you close it (it remembers); on a phone it starts closed to save space. It shows mouse or touch controls to suit the device, and links to all the keyboard shortcuts. **Esc** closes it.
- **Mouse controls.** Left-click selects things and walks. Right-drag orbits or looks around, middle-drag pans, and the wheel zooms. Option/Alt + drag also orbits on trackpads.
- **Walking.**
  - Space jumps, and Q / E turn.
  - Walls and furniture between the camera and your figure fade out, so your figure is never hidden. Zooming out lifts the camera over the walls.
  - In Walk mode, furniture only moves after you press **Move**, which prevents accidental drags.
  - Doors swing open and shut smoothly.
  - The common corridor and lift lobby outside the front door can be walked, and you can't step off the edge.
- **Versions and history.** Your design saves continuously on each device. Under **File → Versions & history** you can save named versions of each design option. A safety copy is kept automatically just before any reset or restore.
- **Doors.** Tap any door in 2D or 3D to open or close it, or use the all-doors button.
- **Layout checks.** The **Checks** tool flags five problems (walls count, so furniture in the next room is never reported as too close), and a badge shows the count:
  - furniture that stops a door from opening (the blocked swing shows red on the plan);
  - furniture standing in a doorway, up to 300 mm either side of the wall, even where the door swings the other way;
  - overlapping items;
  - walkways under 600 mm;
  - a desk with less than 750 mm behind its chair, which you need to pull the chair out and stand up.

  While you drag an item, its clearances to walls are colour-coded: green from 800 mm, amber from 600 mm, and red under 600 mm.
- **Layers.** **Hacking** highlights the walls you can remove and fades the furniture. **Electrical** shows only the lighting and power points.
- **Custom items.** Add any product by name and W × D × H, with colour. It's saved under **My items** for reuse.
- **Colours and materials.** Choose fabric for sofas, wood for loose furniture, and laminate for carpentry (with "use on all carpentry"). Colours show in 3D and tint the plan.
- **Touch screens.**
  - An on-screen joystick lets you walk in Walk mode.
  - Double-tap a floor to walk there.
  - Twist two fingers to rotate the selected item.
  - Pinch to zoom.

- **Floor plan to scale.** Every wall, column, door and window is placed from the vector linework of HDB's 16th–47th storey plan for unit 509, measured against the plan's own scale. The outer size (12.68 m × 9.05 m) matches it to within 0.2%, and internal walls to within about 15 mm. An overlay of the model on the brochure is checked after every change to walls or windows. The dimension strings show HDB's own figures, measured to wall faces.
- **Walls.** Selecting a wall tells you what you can do with it:
  - **Structural:** can't be hacked.
  - **Wet area:** needs waterproofing and HDB approval.
  - **Hackable partition:** needs an HDB renovation permit.
- **Flooring and paint per room.** Six flooring types with tones, and 10 paint colours. You can apply one flooring across every dry room.
- **About 60 furniture, appliance and carpentry items**, including storage and bunk beds, a wall-mounted TV, a standing desk, a dishwasher, a tall oven unit, a stacked washer-dryer, a ceiling drying rack, a water heater, an aircon condenser and a piano at real sizes in mm.
  - Drag them in 3D or 2D. They snap to a 50 mm grid and to walls.
  - Clearances to the walls show in the plan.
  - An item is flagged when it overlaps a wall or another piece.
- **Measure tool** on the plan.
- **Layouts.** Undo and redo, autosave, named layouts, and a layout code for sharing.

## Rendering

The 3D view borrows techniques from architectural and product visualisation tools (Enscape, Twinmotion, KeyShot):

- **Contact shadows.** Soft shadows where walls meet the floor and under furniture make the model read as solid. They're calculated once and only re-calculated when walls or furniture change, so they cost nothing per frame.
- **Progressive refinement.** While the camera moves, resolution adapts to keep motion smooth. When it stops, one sharper frame is drawn at full screen resolution.
- **Two-point perspective.** In first person, walls stay vertical when you look up or down, as in architectural photography.
- **Realistic look** (View → Look → Realistic, the default). Materials have wood grain, fabric weave, stone veining and a woven rug pattern. Furniture is modelled the way it's made: sofas have a plinth, rolled arms, plump seat and back cushions, scatter pillows and tapered legs; dining and coffee tables have rounded, bevelled tops, aprons and turned legs (the coffee table has a lower shelf); dining chairs have tapered legs, a shaped seat and a curved back rail. Beds have an upholstered frame on tapered legs, a channel-tufted headboard, a duvet that drapes over the sides with a folded top, a throw, and sleeping and euro pillows. Wardrobes have separate door panels with shadow gaps, long bar handles and a recessed plinth. Desks have a drawer pedestal (built-in) or tapered legs (loose), with a monitor, keyboard and lamp. Office chairs have a five-star base with castors. Bedside tables, dressers and sideboards have drawer fronts with pulls. Edges are softly rounded so they catch the light, and wood grain and fabric weave are subtle rather than streaky. Windows are bare, as HDB hands them over, so nothing blocks the glass or the view. A few vases and books dress the tables. Light and reflections come from an environment map of the room, as in Enscape or D5, and the walk view has a soft vignette. Everything is generated in code, so nothing extra downloads. **Fast** switches back to plain colours for older phones.
- **Natural lens.** First person uses about a 24 mm lens (about 75° across the screen), not an ultra-wide view that distorts rooms. Small rooms such as bedrooms use a 16 mm lens, as estate photographers do.
- **Interior-photo viewpoints.** Going to a room at eye level puts you just inside its door, looking along the room's longest clear view. An open door right beside you hides so it doesn't block the view.
- **Hacking layer.** Removable partitions are green and wet-area walls are amber, each tagged with its length on the plan. Structural walls stay black.

## Performance

- The 3D scene is built once and then updated incrementally. Only the furniture that changed is rebuilt.
- Shared geometry keeps memory low.
- Shadows recalculate only when the scene changes. There are no per-lamp point lights.
- Resolution adjusts itself to keep motion smooth on slower devices.
- Frames are drawn only while something is moving, plus one sharper frame when it stops, so the page does no work while idle.
- The 3D engine (three.js r128) loads from a CDN. If it can't load, the app falls back to the plan view.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| R / Shift+R | Rotate selected item |
| Delete | Delete selected item |
| Ctrl+D | Duplicate |
| Arrows (Shift) | Nudge by 10 mm (100 mm) |
| M | Measure tool |
| Tab | Swap plan and 3D |
| B | Before / After |
| Space | Jump (Walk mode) |
| Q / E | Turn (Walk mode) |
| W A S D | Walk (in Walk mode) |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| Esc | Deselect / cancel placing |
| ? | Show all shortcuts |

## Notes

- Map data © OpenStreetMap contributors, under the ODbL (`estate-osm.json`). Google Maps data isn't used because its terms don't allow copying it into another map.

- HDB rules always win over this app. Structural elements, the household shelter's walls, and wet-area tiles in the first 3 years can't be hacked.
- Geometry is measured from the vector drawing in HDB's sales brochure, typically to within about 20 mm. The brochure plan is indicative, so check critical sizes (built-in carpentry, appliances) on site after key collection.
