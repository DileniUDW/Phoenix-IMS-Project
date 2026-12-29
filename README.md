# Phoenix Institute Management System

A **Java 17 desktop application** for managing students, lecturers, staff and daily operations at a training institute. Built with Swing, FlatLaf, JDBC and MySQL.

## Protecting student history

<img src="./records.svg" width="100%" alt="The service locks a student record and checks linked history before allowing deletion.">

A duplicate registration and a student leaving the institute need different outcomes. A mistaken entry may be removable, but deleting a former student could break the link to an earlier payment or exam result.

The service locks the student record inside a transaction and checks for payments, attendance and exam results. It checks payments in both the legacy and current systems. If it finds linked records, it blocks deletion and suggests marking the student **Inactive** instead.

## Inside the desktop app

| Area | What staff can do |
| --- | --- |
| Student records | Search and filter profiles, update contact details and track changes in status. |
| Teaching | Review lecturer assignments, courses, subjects and timetables. |
| Finance | Review payments and outstanding balances with the appropriate permissions. |
| Administration | Manage accounts and roles, then review changes in the audit log. |

## Design choices

- **Local data entry** — Names can include Sinhala and Tamil letters. The application normalises local and international mobile number formats.
- **Profile photos** — The app checks image content, scales photos to a maximum side of 512 pixels and re-encodes them to remove embedded metadata.
- **Access control** — The service layer checks permissions even when the interface already hides an action.

This overview contains no student records. The application source is private.

[More work by Dileni](https://github.com/DileniUDW) · [SkillHub](https://github.com/DileniUDW/SkillHub-Project) · [StyleX](https://github.com/DileniUDW/StyleX-Project)