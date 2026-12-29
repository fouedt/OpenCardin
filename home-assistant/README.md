# Home Assistant example

The example uses the entity names produced by the baseline configuration. Actual entity IDs may differ; verify in Developer Tools > States. It is an optional template example, not a complete Home Assistant configuration. If `template:` already exists, merge the list entries rather than duplicating the key. Alternatively create the two template helpers through the UI.

Only a closed position is observed: native cover state "open" means not closed, not a measured fully open position. Do not use the cover to infer direction or percentage. The cover is unavailable if its feedback is unavailable; the original stop button is independent of the cover availability. Do not test movements remotely on an unvalidated gate. Notifications and personal dashboard configuration are intentionally excluded.
