# 1. Functional Requirements

## 1.1 User Management

### FR-001: User Authentication

The system shall allow registered users to
authenticate using their credentials.

### FR-002: System Administrator Management

The system shall allow the System Administrator
to manage user accounts across the entire system.

### FR-003: Line Manager Permissions

The system shall allow the Line Manager
to manage user accounts associated with
their assigned transport route only.

## 1.2 Passenger Management

### FR-004: Vehicle Tracking

The system shall allow passengers to view
available vehicles on an interactive map.

### FR-005: Seat Reservation

The system shall allow passengers to submit
seat reservation requests to drivers.

### FR-006: Reservation Cancellation

The system shall allow passengers to cancel
pending or accepted seat reservations
before the vehicle departs from its designated stop.

## 1.3 Driver Management

### FR-007: Passenger Location Tracking

The system shall allow drivers to view
available passengers on an interactive map,
subject to location-sharing availability.

### FR-008: Reservation Requests

The system shall allow drivers to view
incoming seat reservation requests.

### FR-009: Reservation Request Processing

The system shall allow drivers to accept
or reject incoming seat reservation requests.

### FR-010: Driver Queue Viewing

The system shall allow drivers to view
their current position in the driver queue.

## 1.4 Driver Queue Management

### FR-011: Automatic Queue Management

The system shall automatically organize
drivers in the queue according to the
defined queue management rules.

### FR-012: Manual Queue Management

The system shall allow the Line Manager
to manually modify the driver queue
for their assigned transport route.

## 1.5 Transport Route Management

### FR-013: Vehicle Management

The system shall allow the System Administrator
to manage vehicle records across the system.

### FR-014: Route Management

The system shall allow the System Administrator
to create, update, and manage transport routes.

The system shall allow the Line Manager
to manage vehicles associated with
their assigned transport route.

# 2. Non-Functional Requirements

## 2.1 Security

### NFR-001: Authentication Security

The system shall ensure that only authenticated
users can access protected system features.

### NFR-002: Role-Based Access Control

The system shall enforce role-based permissions
to prevent users from accessing unauthorized
features or data.

### NFR-003: Data Protection

The system shall protect sensitive user data
during transmission and storage.

## 2.2 Performance

### NFR-004: Response Time

The system shall respond to 95% of normal
user requests within 3 seconds under
the agreed system workload.

## 2.3 Availability and Reliability

### NFR-005: System Availability

The system shall maintain a monthly availability
of at least 99.5%, excluding scheduled maintenance.

### NFR-006: Location Information

The system shall display the timestamp
of the latest available location update
for vehicles and passengers.

## 2.4 Usability

### NFR-007: User Interface

The system shall provide a user-friendly
interface that enables users to perform
their assigned operations easily.

# 3. Business Rules

## BR-001: User Roles

Each user shall have a role that determines
the operations they are authorized to perform.

## BR-002: Line Manager Access

A Line Manager shall only manage users
and vehicles associated with their assigned
transport route.

## BR-003: Driver Queue Organization

The driver queue shall be organized
automatically by the system.

The Line Manager shall also have the authority
to manually modify the queue.

## BR-004: Reservation Request Status

A seat reservation request shall remain
pending until the driver accepts or rejects it.

## BR-005: Reservation Cancellation

Passengers shall be allowed to cancel
pending or accepted reservations
as long as the vehicle has not departed
from its designated stop.

## BR-006: Reservation After Departure

Passengers shall not be allowed to cancel
reservations after the vehicle has departed
from its designated stop.

## BR-007: Passenger Location Visibility

Passenger locations shall only be displayed
when location information is available
and the applicable location-sharing rules
are satisfied.


# 4. System Constraints

## CON-001: Internet Connectivity

The system requires an internet connection
to provide real-time tracking and communication
between users.

## CON-002: GPS Availability

Vehicle and passenger location tracking
depends on GPS availability and location
permissions on the user's device.

## CON-003: Mapping Services

The map functionality depends on an external
mapping service and its available APIs.

## CON-004: Network Limitations

The system must consider the possibility
of unstable internet connectivity
in rural areas.

## CON-005: Location Permissions

The system cannot retrieve a user's device
location without the required location
permissions.