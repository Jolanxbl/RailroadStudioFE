# Elevation layer

This branch documents a patch against `scottanderson/railroad.studio` that adds
an **Elevation** layer to the Map tab.

The map is drawn from above, so an object's Z value was previously invisible in
the interface: the editor showed numbers only. With the layer on, track is
colored by absolute height (blue is lowest, orange is highest) and every
industry and turntable is labeled with its height in meters.

## Getting the change

The patch is attached to the conversation that created this branch, as
`elevation-layer.patch`. Apply it to a checkout of the fork:

    git clone https://github.com/Jolanxbl/RailroadStudioFE.git
    cd RailroadStudioFE
    git apply /path/to/elevation-layer.patch

## Build and run

Node.js 24 and npm are required.

    npm ci
    npm start

Open http://localhost:8080/, open a .sav file, then use Layers, Elevation in the
Map tab.

## Testing status

No save file was available when the patch was written, so the layer has not been
seen with a real save. The repository checks pass: `npm run check` and
`npm run build`. Review the code and test it with a save before sending it
upstream. It was written with an AI assistant.
