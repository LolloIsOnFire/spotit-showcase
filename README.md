# SpotIt

**A React Native app for finding nearby activities and coordinating short-lived meetups.**

> Public product and engineering case study. The application source, backend identifiers, credentials, and user data remain private.

## Product idea

SpotIt is designed for the moment when someone wants to do something nearby but has no fixed plan or group. People can browse temporary activities on a map, filter them by distance or category, join an event, and coordinate in its chat.

The current application covers food, drinks, concerts, walking, running, gyms, parks, beaches, cinema, and nightlife. Events have a location, owner, participant count, start and expiry data, and an event-specific conversation.

## Architecture

```mermaid
flowchart TB
    APP[Expo / React Native app]
    ROUTER[Expo Router]
    STORE[Zustand application store]
    MAP[React Native Maps and Expo Location]
    AUTH[Supabase Auth]
    DB[(Supabase Postgres)]
    RT[Supabase Realtime]

    APP --> ROUTER
    APP --> STORE
    APP --> MAP
    STORE --> AUTH
    STORE --> DB
    RT --> STORE
```

Expo Router owns navigation across onboarding, authentication, permissions, tabs, categories, event creation, chats, profiles, and settings. Zustand keeps the session-facing state for events, joined activities, active chats, filters, selected events, and theme. Supabase provides authentication, persisted application data, and realtime updates.

## Main flows

```mermaid
sequenceDiagram
    participant U as User
    participant A as SpotIt app
    participant S as Supabase
    U->>A: Sign in
    A->>S: Restore auth session
    S-->>A: User identity
    A->>S: Load profile, active events, participation
    S-->>A: Current records
    A->>S: Subscribe to event and message changes
    S-->>A: Realtime updates
    U->>A: Join or create an event
    A->>S: Persist change
    S-->>A: Updated event and chat state
```

## Implemented in the private project

- Email/password authentication and session restoration through Supabase.
- Onboarding and location-permission flows.
- Interactive map-based discovery with custom markers.
- Category browsing and distance filtering.
- Event creation, editing, deletion, joining, and leaving.
- Active and expired participation views.
- Event chat with realtime message previews.
- User profiles and profile editing.
- Central Zustand state synchronized with Supabase tables and realtime channels.
- Expo configuration for Android and iOS location permissions.

These points are based on the private repository and its routes, data store, and commit history. They do not claim production deployment or app-store release.

## Technology

- React Native 0.83 and React 19
- Expo SDK 55 and Expo Router
- Supabase Auth, Postgres, and Realtime
- Zustand 5
- React Native Maps and Expo Location
- NativeWind and custom React Native components
- AsyncStorage-backed session persistence

## State and data handling

On initialization, the app restores the authenticated user, loads the profile and active events, resolves event participation, and builds active and recent chat summaries. Realtime subscriptions update event lists and chat previews after inserts, updates, and deletes.

Session changes clear account-specific state and remove old realtime channels before new subscriptions are created. Event expiry is part of the query and presentation model, so completed meetups can move into a small history view without remaining discoverable as active events.

## Current limitations

- The app is in active development and has no documented production release.
- Automated test coverage is not present in the current repository.
- Backend schema, row-level security policies, and production monitoring are not documented in source.
- Some category counts and labels are static presentation data.
- Error handling and offline behavior need a dedicated reliability pass.
- Accessibility, device coverage, and app-store readiness have not been formally accepted.

## Security note

The private project currently contains a Supabase project URL and anonymous client token in source. They are excluded here. Before any application code is published, the token should be rotated, configuration should move to environment variables, and Supabase row-level security policies should be reviewed against every table and realtime channel.

## Disclosure boundary

This repository contains documentation and synthetic architecture diagrams only. It does not contain application source, backend identifiers, tokens, database contents, private images, user profiles, chat messages, local filesystem paths, or screenshots from a live account.

