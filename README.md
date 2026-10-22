# RouteMetria

Simulation of international freight transport and logistics.

Course: Information Security of Infrastructure Systems, Faculty of Technical Sciences, University of Novi Sad.

## Scope

- Configure transport networks, fleets, shipments, terminals, and routes.
- Simulate movement, loading, unloading, queues, and border processing.
- Recalculate routes or record delays when network conditions change.
- Distinguish simulated ground truth from reported locations and detect suspicious transport events.

## Architecture

The specification requires Clean Architecture and SOLID principles. Routing, logistics rules, and discrete-event simulation are separate from report validation, storage, and the map interface.

## Specification

[Technical specification (PDF, Serbian)](docs/RouteMetria_Tehnicka_specifikacija.pdf)

The PDF defines the requirements, acceptance tests, and reference scenario. Application code has not been added yet.
