1. Newmont gathers data from drill sites and use their own internal and open source software to translate it into JSON which is easily loaded by our program. The data in this file includes:

 * Coordinates of the drill site
 * Local coordinates of the individual survey holes, including the downhole locations (The surveys are often not straight holes)
 * Types of minerals found in each of the holes
 * Concentrations of given minerals at each depth

2. Almost everything in the application depends on data being loaded, so the first thing the application does when the page is loaded is to load the JSON data. The application uses a synchronous ajax call to retrieve the JSON file(s) from the Newmont servers. We use a JavaScript object, MiningProperty, to represent the details of the property in a format which is easier to pass to the rendering engine - for example, storing points as a threejs THREE.Vector3 object, instead of an array (as is done in the JSON).

3. The application represents drill survey data using lines and mineral data using cylinders. These are both easy to render with three.js. The cylinders are  drawn on a coordinate plane with the axis scale labeled. A topographical map of the area is overlayed. This data will be obtained by querying an external database.

4. Once the view has been added to the screen, the application overlays an interface to help the user interact with the data. Individual components of the interface include:
 * Controls to allow the user to pan, rotate, and zoom on the data
 * A file menu to let the user select other drill sites to view
 * An area that allows the user to change the type of mineral they are viewing
 * A slider that changes the cutoff concentration of the given material, in case they are only interested in large deposits.
