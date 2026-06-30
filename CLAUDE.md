# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an RSS subscription management app for developers to track daily news, RSS feeds, and various subscription services (GitHub, ChatGPT, IDEA, Docker, Cursor, etc.). The project is currently in the planning/design phase.

**Target Platform**: React Native (based on Tasks.md)

## Current Project Phase

This repository is in **pre-implementation** stage. All current content is design and planning documentation in `/docs`:

- **PRD.md**: Product requirements - core features include RSS feeds, subscription tracking, expiration reminders
- **IA.md**: Information architecture - 3-tab structure (Home/首页, Subscriptions/订阅, Profile/我的)
- **UserFlow.md**: Key user journeys through the app
- **DesignSystem.md**: Visual design tokens
- **PrototypePlan.md**: List of screens to be prototyped
- **Tasks.md**: Development roadmap

## Design System

When implementing UI components, use these specifications from `docs/DesignSystem.md`:

- **Primary color**: `#4F7CF7`
- **Danger color**: `#FF5B5B`
- **Typography**: 16px, 14px, 12px
- **Buttons**: 12px border radius, 48px height
- **Cards**: 16px border radius, 8dp shadow
- **Base spacing**: 16px

## App Structure

### Navigation (3 tabs):
1. **Home (首页)**: RSS feed list, search, categories, trending
2. **Subscriptions (订阅)**: Track GitHub tokens, ChatGPT, IDEA, Cursor, Docker Hub subscriptions with expiration dates
3. **Profile (我的)**: Theme settings, notifications, export, settings

### Planned Screens:
- Splash screen
- Login
- Home/RSS list
- RSS detail
- Search
- Subscription list
- Subscription detail
- Add subscription
- Profile
- Settings

## Prototyping Workflow

The project uses Modao (墨刀) for prototyping, configured in `.mcp.json`. When generating prototypes:

1. Use the design specifications from `docs/DesignSystem.md`
2. Follow the screen list in `docs/PrototypePlan.md`
3. Reference the IA structure in `docs/IA.md`

## When Starting Implementation

Once React Native development begins:

1. Set up the project structure following the 3-tab navigation pattern
2. Implement the design system tokens as theme constants
3. Create reusable components for RSS cards, subscription cards, and common UI elements
4. The primary user flow is: Home → RSS item → Detail → Favorite, and Home → Subscriptions → View expiration dates

## Language Note

Documentation is primarily in Chinese (Simplified). When communicating about this project, prefer Chinese unless otherwise specified.
