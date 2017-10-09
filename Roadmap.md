This roadmap serves as a guide for the direction heading towards a final full release. After that, it will be steering some of the long and short term goals of the project.

## Goals of the Project

My goals for this project are as follows.

- A fully spec compliant MQTT client that uses Futures
- A simpler version that can work on embedded or single-threaded systems
- Support for MQTT-SN
- Maybe a MQTT Server

## Current State

- ✅ Packet encoding/decoding
- ✅ Client API
- ⭕️ Persistence API
- ⁉️ Backend

### Persistence API

Right now the persistence API is pretty stable except the following aspects:
- Haven't really fleshed out the story for different persistence session based on connection string (a la Paho client)
- Right now the API takes ownership of the Persistence object. Ideally I'd instead like it to take a `&mut` ref and lock the API user out of access while the Client object is alive. This means that the client can be dropped and started again and still use the same Persistence backing.

### Backend

The backend is a bit of a mess at the moment. The evolution of the backend is as follows:

- 4 Futures, IO/Request/Response/Timeout, are polled together by a core loop that handles the overall state of the session and it's connection. Shared state is handled by a Future Aware Mutex. Requests were polled by the core loop and a Request future was made to handle them.

    This design made state transitions a nightmare and ownership became an issue. It also made smart timeouts that didn't fire if a packet had already been sent within the time difficult.
- 3 Futures, Request/Response/Timeout, are polled by the core loop. The Stream reader and writer were owned by the Request and Response futures respectively, and communication was done with channels. This seemed hopeful, but the shared state object was becoming and issue, and the connect and disconnect cases were special cases that weren't well designed into the flow of the system.
- Like the last one, but the logic for different packet types incoming and outgoing was split into distinct futures.

Right now, the logic for the packet handling is stable, but all the pieces aren't connected together. Given how much I struggled with this, I felt that the entire concurrency story needed to change.

## Future Plans

Right now, my main focus is to get this to a working state where basic session with a MQTT server can be maintained and correctly managed, a beta phase if you will. I haven't had a chance to test the business logic against a real system, so many bugs could surface when we reach this point.

The most important work is transitioning the backend code into an actor system. With that change, the relationship between each part of the main loop will be well defined and work with much better concurrency than what existed previously. It will also make state transitions much more straight forward and reliable. A description of the actors involved will be posted soon.

The roadmap for the first beta is:

- Completely functioning back-end code.
- A simple client interface that allows publish and subscribe.

### Timeframe

As of writing, I am currently a Australian University student. So my ability to work on this project is pretty limited to my holidays and any time I can set aside to work on this. In relation to this year, 2017, December I'll be working on bringing an actor model to Rust so that this project can move forward. carlleche has already put some work into a actor model called kabuki. I've offered to help him get both the framework and the scheduler working, so hopefully that will be coming soon.

I don't expect this to be ready until early to mid 2018.