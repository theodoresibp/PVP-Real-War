# PVP Real War

Android augmented-reality first-person shooter using the device's live rear camera as the game background.

## Product direction

The game has two major modes:

- **Single Player** — camera-based AR shooting against AI enemies, with survival waves and missions.
- **Multiplayer PVP** — Team Deathmatch in a **shared physical arena**. Players must be in the same real-world location, even when connected over the internet.

Each player renders the world through their own phone camera. Camera video is never streamed to other players; only gameplay and spatial data are synchronized.

## Agreed PVP requirements

| Area | Decision |
|---|---|
| Match type | Team Deathmatch |
| Connectivity | Local Wi-Fi without internet, or internet across different networks |
| Physical location | All players share the same physical play area |
| Camera | Independent live camera on each device |
| Calibration | QR-based calibration and shared-anchor option |
| Movement | Players move freely within a bounded play area |
| Player count | Scalable; initial target is 2v2 |
| Expansion | 3v3 and larger matches after performance validation |

## Technical direction

- **Engine:** Unity 6 LTS
- **Language:** C#
- **AR:** AR Foundation with ARCore on supported Android devices
- **Networking:** Netcode for GameObjects with Unity Transport
- **Online connectivity:** Evaluate Unity Relay/Lobby for internet sessions
- **Local connectivity:** Direct LAN host/client connection
- **Authority:** Host-authoritative prototype first; strengthen server authority and anti-cheat validation before competitive release.

Package versions and ARCore compatibility must be verified and pinned when the Unity project is created.

## Architecture principles

1. Keep combat/game rules independent from Single Player and Multiplayer modes.
2. Keep each device's camera feed local. Never transmit camera video as part of normal gameplay.
3. Separate local AR tracking coordinates from the shared arena coordinate system.
4. Use a QR marker as an offline-capable initial spatial reference. Continue tracking with ARCore after calibration and provide a re-calibration flow if tracking quality degrades.
5. Provide a shared-anchor path for supported online sessions, subject to ARCore/Cloud Anchor requirements and device compatibility.
6. Synchronize player pose, aim direction, shot events, hit results, health, team, and match state—not raw camera frames.
7. Validate hits and damage through the match authority. Do not trust client-reported damage.
8. Include a bounded play-area boundary and safety prompts; do not encourage players to move without watching their surroundings.

## Planned modules

- `Core`: game state, session lifecycle, player identity
- `AR`: camera, AR session, tracking, calibration, coordinate alignment
- `Combat`: weapons, firing, hit validation, damage, health, ammunition
- `SinglePlayer`: enemy AI, waves, missions, boss encounters
- `Multiplayer`: LAN, online, lobby, teams, player synchronization, spatial synchronization
- `UI`: main menu, mode selection, calibration, lobby, HUD, results

## Development milestones

1. Create and validate the Unity Android project and AR camera background.
2. Implement weapon presentation, aiming, firing, and local hit detection.
3. Build a playable Single Player prototype.
4. Prove shared physical coordinates with two ARCore Android devices using QR calibration.
5. Add local Wi-Fi Team Deathmatch, initially 2v2-capable in architecture.
6. Add internet sessions and shared-anchor support.
7. Expand player count and add match history, statistics, and ranking.

## First validation target

Two ARCore-compatible Android phones in the same room:

- Both show their own live camera feed.
- Both scan the same arena QR marker.
- Each device tracks its own movement relative to the shared arena origin.
- Each device can render the other player's virtual representation at a consistent physical position.
- No camera video is uploaded or sent to the other device.

Do not treat the first milestone as complete until spatial alignment remains stable while both players move around the arena.
