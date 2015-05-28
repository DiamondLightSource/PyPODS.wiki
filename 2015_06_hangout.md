# Hangout agenda
Discussion about the future of webPODS, thoughts, requirements, priorities and understanding what resources are available

## Current implementation
TC - My understanding of the current implementation
- Websocket interface to PVmanager written in Java (and partial implementation in Python)
- Security provided by wss:// only
- Messages are serialised JSON
- Clients subscribe to channels and server produces event messages when they update
- Clients can Pause/Resume (_where is this used?_)
- Clients can Write to channels (if allowed) and received write notifications (_where is this used?_)
- Rate limiting per subscription as well as per client (_where is this used?_)

## Use cases
### TC - Zebra2 web gui
- Zebra2 is a position compare and capture trigger box for doing continuous scanning
- Flowchart area widget: Drag blocks around and reconnect them, sending x, y, and routing to PVs
- Text input, Text update, Combo box, LED group, Command button, Toggle button widgets: When you click on one of the blocks, open a new pane with some of these widgets in to allow you to configure the block
- Graph widget: Graphing of a continuously growing waveform of points representing captured positions and times

### TC - AreaDetector configuration gui
- As above, but each block is an areaDetector driver or plugin

### TC - Continuous Scan Server web gui and API
- As above, but the flow chart is a hardware representation of what can be triggered by what
- Also needs to accept RCP calls to do certain kinds of scan

### WR - Machine status display
- Read only access to common machine pvs

## Requirements/Concerns with current implementation
### Security
MD - The design of webpods is shallow.  It runs as one process which is both
a http/websocket server, and a CA client.  Its security is derived
entirely from the application code, and http server (tomcat).  A failure
in either of these could give access to our CA subnet.

TC - some articles I found on security over websockets
- http://crossbar.io/docs/Secure-WebSocket-and-HTTPS/
- https://devcenter.heroku.com/articles/websocket-security#authentication-authorization
- http://jwt.io

### Scalability
TC - The current application talks to a single server. If this was to grow and the number of clients increased, then what mechanisms are there for fail-over, load balancing, etc? Are we worried about this?

### Keepalive
TC - Still to be implemented. Vital to know if our status displays are up to date or frozen because the server has died...

### Binary transfer
TC - This is another thing to think about that doesn't need to be implemented yet. Other projects have used MsgPack as a drop in replacement for JSON for transferring large amounts of data
- https://github.com/tavendo/WAMP/blob/master/spec/basic.md#realms-sessions-and-transports

### RPC
TC - This is needed for the Scan server API and web gui. Could we use messages that look like JSON-RPC?
- http://www.jsonrpc.org/specification

## Instrospection of RPC
TC - For the Scan server API I would like to have some introspection methods to see which RPC calls are available. Should this be at my application level, or at the webPODS protocol layer?
- http://crossbar.io/docs/Registration-Meta-Events-and-Procedures/#procedures

### Best way to send a growing array with webPODS
TC - This is needed for the Zebra2 web gui. It contains an array of up to 10 million float64s, that gradually grows over time. It seems very wasteful to send the entire array to the client. Should a mechanism for supporting this be built into the specification, or just do something custom at the application level?

### Parameter specification for a generic CS widget tool kit
TC - I would like have a go at defining the parameter specification for the javascript widgets *before* we write them! I would like to make an OPI js loader that took an XML (or JSON) file containing a series of widgets with absolute placements, and created the javascript versions of these on a page. Hopefully we could make these parameters generic enough that they could be used in future versions of BOY as well. We could leave the layout information out for now and let that be defined in the HTML/JS/CSS.

### How do VTypes map to EPICS V4 normative types?
TC - This may be outside the scope of this, but it would be nice to consider that as we move to EPICS V4 normative types, they could be transferred with the same structure over webPODS. This would ease client development using those same structures...
- https://github.com/diirt/diirt/wiki/JSON-serialization-for-vTypes-v1
- http://epics-pvdata.sourceforge.net/alpha/normativeTypes/normativeTypes.html

## Resources
- TC has a student starting 22/06/15 working for a year on the Zebra2 web gui
- KS has a student starting ??? working for ??? on ???

## Priorities
- ???