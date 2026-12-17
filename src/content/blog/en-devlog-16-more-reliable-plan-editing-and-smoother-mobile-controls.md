---
author: SkillTreq Team
date: '2026-12-07'
description: This update makes plan editing easier, improves mobile drawer behavior,
  and keeps progress and adherence data consistent.
has_value_for_reader: true
locale: en
matches_brand_voice: true
no_fake_urgency: true
no_gamification: true
no_hype_language: true
readingTime: 4 min
slug: devlog-16-more-reliable-plan-editing-and-smoother-mobile-controls
tags:
  - features
  - tech
  - training-plans
  - mobile
  - accessibility
  - progress
  - devlog
title: 'Devlog #16: More reliable plan editing and smoother mobile controls'
type: devlog
---

## What's new for you

You can now replace a movement inside a training plan without rebuilding the plan day. The plan builder keeps the existing slot and its settings while letting you choose a different movement. This is useful when a movement does not fit your current equipment, recovery, or training focus.

Mobile navigation is also easier to control:

- The mobile drawer can be closed by dragging it down.
- Opening a sheet or drawer no longer causes competing scroll locks.
- Focus stays on the panel when a session note or skip-reason sheet opens.
- Overlay behavior is more consistent when moving between panels.

Progress actions now follow one clear definition of completion across the skill library. Undo also checks whether the underlying progress revision has changed before applying. This reduces the chance of undoing a newer action by mistake.

Plan adherence calculations now respect the selected statistics cutoff. Sessions outside that range no longer affect the adherence numerator.

## Why we made these changes

Training plans change as your circumstances change. A movement may be unavailable, too demanding for a given day, or no longer appropriate for the current progression. Rebuilding an entire plan to make one substitution adds unnecessary work and can introduce mistakes. Replacing a movement in place keeps the rest of the plan intact.

Mobile controls need to support deliberate training, not interrupt it. Sheets and drawers are used for notes, navigation, and session decisions. If a panel cannot be dismissed with the gesture you expect, or if the page behind it moves unexpectedly, the interface becomes harder to use during a workout.

The same applies to accessibility behavior. When an overlay opens, focus should move to the panel itself. It should not jump directly to an arbitrary text field. This gives keyboard and assistive technology users a clear starting point, while still allowing them to move through the panel controls in order.

We also reviewed how progress and plan data are defined. A library item should have the same meaning of “done” wherever it appears. Undo should refer to a specific change, not only to whether the current value looks familiar. These distinctions matter when several actions happen close together.

For adherence, the reporting window is part of the calculation. Counting activity outside the selected cutoff would make the result appear more complete than the underlying data supports. The calculation now keeps both sides of the measure within the same time boundary.

## Technical details

We moved skill detail undo helpers into a dedicated composable. This separates action handling from undo state and makes the behavior easier to test. We also snapshot progress before the final-step double-click path runs, preventing a rapid repeated gesture from losing the state needed for a correct undo.

Document scroll locking now has one reference-counted owner. Multiple overlays can request a lock without one component releasing another component’s lock too early. This addresses a class of mobile issues where the page could begin scrolling while a panel was still open.

Plan session data now uses one spelling for the automatic skip reason across the client, server, and tests. Shared terminology reduces conditional handling and makes stored session states easier to interpret.

We also tightened repository safeguards and dependency handling. Permission-denial rules are now tracked with the project settings, and selected dependencies are pinned to audited versions. These changes do not alter the training workflow, but they make future changes easier to review and reduce avoidable variation between environments.

## What's next

Our next focus remains the beta roadmap: continuing work on the training plan calendar, activity summaries, and personal records. We will use the same approach in those areas: define the data boundaries first, then make the interface reflect them clearly.
