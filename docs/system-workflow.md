# System Workflow

## 1. Academic Scheduling

1. Admin adds academic resources, faculty members, subjects and student groups.
2. Faculty availability and room requirements are recorded.
3. Admin provides the scheduling period and required academic sessions.
4. The optimisation engine generates a feasible timetable.
5. Scheduling conflicts and unallocated sessions are reported.
6. Admin reviews and publishes the timetable.

## 2. Infrastructure Maintenance

1. Student or faculty member submits an infrastructure complaint.
2. Complaint is recorded in the system.
3. Maintenance staff receives the assigned request.
4. Staff investigates and updates its status.
5. If a room becomes unavailable, its availability is updated.
6. The system checks whether existing academic sessions are affected.

## 3. Schedule Impact Analysis

1. A classroom or laboratory is marked unavailable.
2. The system identifies all sessions assigned to that resource during the affected period.
3. The optimisation engine searches for suitable alternatives.
4. Candidate rooms are checked against capacity, equipment and scheduling constraints.
5. If no suitable room exists, alternative time slots are evaluated.
6. Proposed changes are presented to the administrator.
7. Approved changes are applied to the academic timetable.

## 4. Important System Rules

- Published timetable changes require administrator approval.
- A room cannot be allocated to overlapping sessions.
- Faculty members cannot have overlapping academic sessions.
- Student groups cannot attend multiple sessions simultaneously.
- Room capacity must meet the required student strength.
- Laboratory sessions must use rooms with the required equipment.
- Maintenance-related room unavailability must be considered during allocation.

## 5. Failure Scenarios

The system should handle situations where:

- No suitable alternative room is available.
- Multiple rooms become unavailable.
- A faculty member becomes unavailable.
- A maintenance request remains unresolved.
- Two administrators attempt to modify the same timetable.

These situations should be handled without silently overwriting existing schedules.
