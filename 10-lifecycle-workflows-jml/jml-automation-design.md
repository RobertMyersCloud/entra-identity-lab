# Phase 10 - JML Automation Design

## Design Position

Lifecycle automation should support identity governance without creating uncontrolled access changes.

## Lifecycle Areas

| Area | Purpose |
|---|---|
| Joiner | Prepare access for new users |
| Mover | Adjust access when users change roles or departments |
| Leaver | Remove or disable access when users leave |
| Contractor lifecycle | Govern temporary or external access |

## Initial Lab Approach

| Area | Decision |
|---|---|
| First step | Baseline inventory only |
| Workflow execution | Deferred |
| User disablement | Deferred |
| License removal | Deferred |
| Group removal | Deferred |
| Pilot scope | Test users only |
| Evidence source | Microsoft Graph exports |

## Safety Position

Phase 10 starts with inventory and planning only. No Lifecycle Workflow will be run until the workflow design and target users are documented.
