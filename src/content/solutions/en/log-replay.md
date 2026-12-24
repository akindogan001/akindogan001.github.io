---
title: Site Log Analysis and Traffic Replay
summary: An analysis tool that imports the daily logs of a robotic warehouse site and replays the traffic flow and process details on a map.
category: monitoring
layers: [field, integration, decision]
stack: [csharp, dotnet, webview2, react, typescript]
order: 5.5
flow:
  - { type: device, label: "Robots, terminals and site services (daily logs)", layer: field }
  - { type: service, label: "Import and format detection", layer: integration }
  - { type: store, label: "Local cache + merged time index", layer: integration }
  - { type: ui, label: "Replay on the map and event feed", layer: decision }
decisions:
  - decision: The log format is detected from the column headers in the content, not from the file name.
    why: Different components can write different formats under the same file name; the content is the more reliable source.
  - decision: Robot positions are written to the cache as separate columns during import.
    why: Playback never has to go back to the raw file, so moving along the timeline stays smooth.
    cost: The cache takes more space.
  - decision: All sources are merged into a single time index during import.
    why: Many files do not have to be sorted again on every open; events from different sources are read on the same timeline.
---

## Problem

When there was a delay or a stop on site, the cause was scattered across many log files in different formats. Reading them one by one made it hard to see what had actually happened at that moment.

## Approach

- A full day's log folder is imported at once, and the format of each file is detected automatically.
- The different identities of the same device across logs are joined in one device record.
- Robot movement is replayed on the map along a timeline, with events shown as a feed at the same moment.
- Important moments can be marked and reviewed later.
