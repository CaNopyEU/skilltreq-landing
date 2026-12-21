---
author: SkillTreq Team
date: '2026-12-21'
description: This update gives you more control when editing workouts and plans, adds
  quick warm-up and cooldown routines, expands movement libraries, and improves movement
  detail visuals.
has_value_for_reader: true
locale: en
matches_brand_voice: true
no_fake_urgency: true
no_gamification: true
no_hype_language: true
readingTime: 3 min
slug: devlog-17-more-control-over-workouts-plans-and-movement-detail
tags:
  - features
  - tech
  - training
  - movement-analysis
  - libraries
  - devlog
title: 'Devlog #17: More control over workouts, plans, and movement detail'
type: devlog
---

## What's new for you

You can now make corrections to a logged workout without rebuilding it from the beginning. Edit the exercises, change their order, and update progression details after the session is saved. This is useful when a session did not match the original plan or when you recorded an exercise incorrectly.

Plans can now span several groups. This supports routines that combine different training areas while keeping them in one plan and calendar view.

The quick action menu now includes warm-up and cooldown routines. You can add these around your main work without creating a separate plan. The routines are intended for short preparation and recovery blocks that fit into an existing session.

Movement detail has also expanded. Supported skills can show foot pressure zones, a top-view track, and a fading pressure trace. These views provide more context about where pressure is applied and how movement changes through its phases.

Three beginner libraries were added:

- Ice skating
- Inline skating
- Snowboarding, including dryland drills

The library checks were also tightened. An equipment library without the required tags now fails validation instead of being treated as a review item. This helps keep equipment data consistent before it reaches training content.

Finally, we fixed an issue where an open navigation sheet could blank the rest of the app. The navigation sheet now stays within the expected layout.

## Why we made these changes

Training records are useful only when they reflect what actually happened. Editing a logged workout lets you correct exercise order, progression, or selection while preserving the session as a useful record.

Plans often cross boundaries between movement groups. Requiring a separate plan for each group made some routines harder to organize and review. Supporting several groups in one plan better matches how athletes structure combined training.

Warm-up and cooldown work is part of a complete session, but it should not require the same setup as the main workout. The quick action menu keeps these routines available without adding planning overhead.

Movement visuals were added to make phase information easier to interpret. A timeline can show when a phase occurs, but it does not always show how contact and pressure are distributed. Foot zones and top-view tracks add spatial context. They are visual references, not a replacement for coaching judgment or direct practice.

The new libraries extend the available training context for beginners. Dryland drills are included for snowboarding because not every session takes place on the slope. This gives athletes a way to record related preparation work in the same system.

## Technical details

We moved the movement phase components out of the skill detail area into a dedicated movement phases module. This gives the visuals a clearer boundary and makes the components easier to reuse as phase data expands.

The movement phase work now includes separate components for pressure zones, top-view tracks, timelines, and shared visual composition. We also added design specifications and mockups before refining the implementation. This helped separate visual decisions from data and component changes.

The interface received a shared card primitive and a consistent overline treatment. Existing screens were updated to use these patterns, with design rules documented for future work. The goal is to reduce small visual differences between training, planning, and library views.

Workout editing uses dedicated state handling for the edited exercise list and progression values. This keeps unsaved changes separate from the stored workout until the update is confirmed.

Library authoring guidance and validation references were refreshed alongside the new skating content. Equipment tag requirements are now treated as validation rules, which makes missing required data visible earlier in the content workflow.

## What's next

We are continuing work on the beta roadmap for the training plan builder, calendar, activity statistics, and personal records. The next focus is improving how planned work and completed sessions connect, so you can review training history without duplicating information.
