# Classroom Architect — v1.0 release preview (RC5 + PlayForge navigation)

Standalone PlayForge development build, based on the complete RC4 application. Download and open `index.html` in Chrome. No installation, network service or account is required. First export a complete workspace backup from the previous version and keep it separately. Import it into RC5 if necessary; browser storage may differ between file paths. Imports replace the workspace, rather than merging it. Encryption remains optional and off by default for new workspaces. Use fictional records until device testing and district data-handling requirements are confirmed.

## Furniture library

The existing 98 placeable objects and nine templates remain available. Choose a category, type a search term (including combinations such as `wide computer`), or use Favorites and Recent. Click the star on a catalog tile to add or remove it from favorites. Recent tracks up to 12 manually placed catalog object types. Reset filters returns to the full library. Catalog preferences are saved separately in local browser storage, do not contain student information, and are not included in workspace backups. Search `PE` to show the sports categories.

Click a catalog tile to add furniture near the visible floor-plan center, or drag it onto a specific spot. Existing manual placement and overlap warnings remain available. Manual placement does not guarantee clearances or avoid all furniture collisions.

## Reusable furniture presets

Select furniture, including grouped computer tables and chairs, and choose **Save preset** in the Inspector. **Manage presets** lets you preview, place, rename, duplicate or delete a saved preset. Select another room in the manager to copy a preset to the current room without copying its class records. Each room retains up to 40 presets of up to 100 objects. A copied preset is independent of its original. Review custom furniture labels and preset names for identifying information before sharing.

Click a saved preset in the library to place it near the visible center, or drag it onto the floor plan. New assignable seats receive fresh station numbers; existing students are not copied. The original narrow Computer station, the wide single-computer table (default 5 ft wide), and two-computer work table (default 5 ft wide, two independent seats) remain available. Adjust dimensions to match real furniture.

Auto Layout now supports saved presets containing 1–12 assignable seats. A multi-seat preset is treated as a fixed-size unit and the requested capacity must be an exact multiple of its seat count (e.g., 24 seats for 12 copies of a two-seat preset). For mixed odd counts, use the built-in two-computer work table option, which automatically adds a wide single station for the final seat. Reposition-existing-stations mode remains restricted to individual catalog seats. Existing solver constraints and approximate spacing apply. Every generated object is manually editable; the preset units are grouped for convenient movement.

## Floor-plan navigation

The collapsible Floor plan navigator shows a simplified map of the current room and the visible viewport. Click the overview to move to a location and zoom in from Fit view. Use the station/space dropdown and Go to location for a precise jump. Focus zooms to selected furniture in Build mode. Pan enables drag-to-scroll without moving objects or assigning students. Middle-mouse dragging also pans. Ctrl + mouse wheel zooms around the pointer. Fit restores the full floor plan. The navigator uses station identifiers and named spaces, not student names, and does not appear in print or presentation charts. Existing adjustable sidebars are still available under View options.

## Existing PE and classroom features

Gymnasium (110 × 75 ft) and Outdoor activity field (180 × 110 ft) templates contain 24 assignable floor spots. The maximum room size remains 200 × 200 ft. Court markings are illustrative, not regulation-certified. PE stations / teams generates 2–12 count-balanced groups and provides a teacher-controlled rotation timer. At zero the timer pauses; choose Next rotation to move the groups. Sessions are temporary and do not alter seating or attendance. All existing connected-space tools, custom zones, manual construction, class rosters, linked classrooms, seating constraints, attendance, print/PNG tools and optional encryption remain in the source.

## RC5 checks performed

Headless Chromium with simulated local storage:
- Catalog search, favorite toggle/filter, recent-item tracking and saved preference serialization.
- Two-seat preset saving, duplication, copying between classrooms and Auto Layout selection.
- Reject incompatible five-seat request using a two-seat preset; eight-seat automatic fit, unique IDs, undo and redo.
- Navigator station jump and pan without changes to furniture; workspace validation and saved-data serialization.
- All ten existing layout patterns generated 16 desks in a synthetic 60 × 50 ft room.
- 22 fictional students assigned, with locked seat and excluded station preserved; shared roster and attendance across two rooms; independent seating chart and backup validation.
- Gym seating, four PE groups (6/6/5/5), next rotation without seating changes.
- Attached storage room added while preserving existing seating assignment.
- Screenshot workflow generated 12 seats using six saved two-computer presets.

No JavaScript page errors were detected in these completed tests. Local-file and localhost navigation were blocked by the test environment; native storage reload, actual device use, physical printing, native encryption and complete encrypted backup recovery were not tested in RC5. Preset drag-and-drop, pointer-anchored zoom and minimap behavior have not been exhaustively tested across devices; use click placement and Fit as alternatives. This is a targeted regression suite, not a full release certification. There is no automatic synchronization between devices, and geometric fit is not a certified safety assessment. These tests apply to the RC5 baseline; the navigation-only release change is checked separately. Publication and device acceptance testing are separate steps.

## Suggested acceptance test before release

Recreate one of your actual computer labs, using both types of wide tables. Export a full backup, import it into a fresh copy, and verify the room, stations and linked fictional class roster. Test panning, printing and switching to the other classroom. Use only district-approved storage and student data practices.

## PlayForge navigation and hosting

- **Back to PlayForge** is visible in the top header and on the locked-workspace screen. It navigates to https://jkramer-cloud.github.io/ in the same tab. Existing autosave and unsaved-change warnings are retained.
- Repository name: `classroom-architect`. Upload `index.html` and `README.md` at the root, then enable GitHub Pages from `main` / `(root)`. Intended app URL: https://jkramer-cloud.github.io/classroom-architect/.
- Export a full backup from the local-file version before changing to GitHub Pages, then import it into the hosted version. Browser storage does not migrate automatically between origins or file paths.
- Intended audience: teachers/staff. The public app contains no actual student records. A staff catalog label is not access control. Local storage on GitHub Pages shares an origin with other apps under the same account; optional encryption does not protect data while unlocked. Use fictional data until school data-handling requirements are confirmed. Do not publish roster files, full backups, or confidential floor plans to GitHub.
- This release retains all RC5 features and storage keys. Actual Chromebook storage, native encryption, and printing remain unverified.
