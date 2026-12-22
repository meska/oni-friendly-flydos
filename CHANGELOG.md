# Changelog

## Unreleased

- When a duplicant picks up a Flydo for a water rescue, stop whatever the Flydo was doing (current chore and worker). Before, a Flydo that started an errand after the rescue was requested could keep working while stored and then raise `FetchDrone.<x>.state should be idle but instead it's:Working`.

## 1.0.2

- Do not start an automatic water rescue while a Flydo is busy with an errand. Picking a working Flydo up could leave its worker in the `Working` state and trigger the game error `FetchDrone.<x>.state should be idle but instead it's:Working` on its next errand.
- Log a warning when a Flydo ends up in storage while its worker is not idle, to make future reports easier to diagnose.

## 1.0.1

- Fix a `MissingMethodException` thrown every second by the water-rescue check after the November 2026 Quality of Life update (build U60), which changed the signature of `MinionGroupProber.IsReachable`. The mod is now compiled against the current game assemblies.
- Log the reason when the Workshop self-updater rejects a downloaded package.

## 1.0.0

- Publish Friendly Flydos on Steam Workshop with dedicated preview artwork.
- Add a built-in Workshop self-updater that validates packages, preserves configuration, and applies updates safely after restart.

## 0.2.17

- Safely discard destroyed move targets when cancelling rescue markers left by earlier versions.

## 0.2.16

- Avoid an exception during colony load when a Flydo rescue destination has already been destroyed before cleanup.

## 0.2.15

- Reuse each Flydo's battery-delivery priority for its automatic rescue errand and keep changes synchronized while the errand is pending.

## 0.2.14

- Cancel automatic rescue errands when their Flydo is removed, preventing orphaned move orders.

## 0.2.13

- Preserve vanilla drowning behavior while a submerged Flydo waits for duplicant rescue.

## 0.2.12

- Remove the custom water-avoidance navigation grid, swim recovery, saved water policy, and station checkbox.
- Automatically ask a duplicant to carry each submerged living Flydo to the nearest dry reachable cell.
- Keep submerged Flydos safe from drowning while an automatic rescue is waiting or in progress.

## 0.2.11

- Allow duplicants to capture living Flydos while they are submerged, then carry the bagged robot to a chosen dry cell.
- Remove pending capture orders after a Flydo reaches dry ground, without making Flydos storable resources.

## 0.2.10

- Keep Flydos visible under Industrial Products without making storage compactors collect them.
- Release Flydos that earlier mod versions already placed inside storage when loading a colony.

## 0.2.9

- Fix the resource inventory count by using `WorldInventory.worldId` instead of the global inventory GameObject world.

## Unreleased

### Changed

- Moved water avoidance from the global mod options to each Soldering Station.
- Persisted the selected water policy on every produced Flydo.

### Fixed

- Count living Flydos as units instead of relying on their zero fetchable mass in the resource row.
- Populate the Flydo resource row before the All Resources screen builds its Industrial Products entries.
- Register Flydos loaded from existing saves directly with their world's resource inventory.
- Re-probe submerged water-avoiding Flydos and switch them to swim navigation, including after loading a save or becoming trapped by a changed cell.
- Let water-avoiding Flydos swim toward dry cells when they are already submerged, without allowing dry Flydos to plan routes into water.
- Corrected PLib checkbox callbacks so station options actually toggle, and shortened the status rows so the custom panel no longer widens the vanilla tabs.
- Made the Soldering Station labels visible on its light background and expanded checkbox rows to a reliable clickable width.
- Kept ONI's asynchronous path-prober classification stable when applying a Flydo water policy, preventing a repeating `KeyNotFoundException` after colony load.

## 0.1.0

- Added automatic safe power-bank selection and a configurable delivery priority.
- Added coordinated colony-minimum production at Soldering Stations.
- Added Flydo water avoidance with a drowning safety fallback.
- Added Flydos to the resource list for counting and click-to-focus navigation.
