Welcome to the **FieldWorkApp** wiki!

# The FieldWorkApp
- A web app monitor
- Eventually consistent.
- Include Field operations to-and-from the OADA-API.
- Scalable to multiple peers.
- Real-time updates via WebSockets.
- User-friendly and intuitive interface.

## Motivation
The FieldWorkApp is a web app to monitor (and eventually consistent) the field operations status to-and-from OADA API. 

## The FieldWorkApp Features

* Connects to an OADA compatible backend.
* Manages **fields** (creation and edition). 
* Manages **Operations** on top of the fields. The FWA defines a status of the field in the operation.
* Updates in real-time all connected devices.
* Monitors progress among devices and fields.



## How to use it

<p align="center">
  <img height="500" src="https://raw.githubusercontent.com/OpenATK/fieldworkapp/master/images/screeshot-fwa.png">
</p>



## How to use it (Video)
<p align="center">
  <img height="500" src="https://www.youtube.com/watch?v=UnBN7haiZ4E">
</p>

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)](https://www.youtube.com/watch?v=UnBN7haiZ4E)

> **Components:**

> 1. **WebSockets** [1]: Interactive communication session between the user's browser and a server.
> 2. **Oada Cache Library** [2]: Framework that connects directly to the database/processing engine.
> 3. **Fields-module** [3]: Fields Module host in an OADA-compliant server.

----------

### References:
 * [1] https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API
 * [2] https://www.npmjs.com/package/@oada/oada-cache
 * [3] https://www.npmjs.com/package/@oada/fields-module


 © [OpenATK](https://github.com/OpenATK)