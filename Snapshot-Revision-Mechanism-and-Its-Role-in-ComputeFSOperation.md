# Snapshot Revision Mechanism and Its Role in ComputeFSOperation

## Overview

The `SnapshotRevision` is a mechanism introduced (in 3.7.0) to efficiently track changes in snapshots. It operates at two levels: the **Snapshot Level** and the **Snapshot Item Level**, enabling the system to avoid redundant checks for files and directories that have not been modified since the last synchronization.

This document explains how `SnapshotRevision` works and how the `ComputeFSOperationWorker` leverages it to optimize synchronization processes.

---

## Snapshot Level: Managing Snapshot Revisions

At the snapshot level, the `Snapshot` class maintains a **revision handler** (`SnapshotRevisionHandler`) that is used to track the overall state of the snapshot. Each time a significant change occurs within the snapshot (e.g., a file is added, deleted, or modified), the revision handler increments the revision number. This ensures that the snapshot's state is always associated with a unique revision.

### Key Features:
1. **Revision Tracking**: A unique revision numbers is associated with each changes in the snapshot.

### Key Functions:
- `Snapshot::revision()`: Returns the current revision of the snapshot.
- `Snapshot::lastChangeRevision(itemId)`: Fetches the last revision when a specific item was changed (see: Snapshot Item Level)

---

## Snapshot Item Level: Tracking Changes to Individual Items

At the snapshot item level, each `SnapshotItem` is equipped with its own `lastChangeRevision`. This field is updated whenever a property of the snapshot item changes, such as:
- Name
- Parent ID
- Type
- Size
- Content checksum
- Timestamps (e.g., created/modified)

When a `SnapshotItem` is modified, it requests a new revision number from the `SnapshotRevisionHandler` of the snapshot and update its `lastChangeRevision` accordingly.

### Key Features:
1. **Fine-grained Change Detection**: Each item's changes are independently tracked, allowing the system to identify modifications at a granular level.
2. **Efficient Updates**: Minimizes unnecessary updates by focusing only on the items that have changed since the last synchronization.

### Key Functions:
- `SnapshotItem::lastChangeRevision()`: Returns the item's last change revision.

---

## ComputeFSOperationWorker: Leveraging SnapshotRevision

The `ComputeFSOperationWorker` uses the `SnapshotRevision` mechanism to optimize the detection of filesystem operations. By comparing the `lastChangeRevision` of snapshot items against the last synced revision, the worker can skip processing items that have not changed. This significantly reduces the overhead of synchronization operations, especially in large datasets with minimal changes.

### How It Works:
1. **Revision Comparison**:
   - During synchronization, the worker retrieves the `lastChangeRevision` of each item.
   - If an item's `lastChangeRevision` is less than or equal to the `_lastLocalSnapshotSyncedRevision` or `_lastRemoteSnapshotSyncedRevision` (depending on the replica side), the item is skipped.

2. **Change Detection**:
   - Items modified in a higher revision are processed for change detection, ensuring that no changes are missed.
     
3. **Snapshot Revision Updates**:
   - If no operations are detected in the current snapshot, the worker updates the `_lastLocalSnapshotSyncedRevision` and `_lastRemoteSnapshotSyncedRevision` to reflect the current revision of the snapshot.


---

## Benefits of the SnapshotRevision Mechanism

1. **Improved Efficiency**:
   - Avoids redundant checks for unchanged files and directories.
   - Reduces the time and computational resources required for synchronization.
   
2. **Scalability**:
   - Handles large datasets efficiently by focusing only on relevant changes.