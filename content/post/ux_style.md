---
title: "Techniques for a Good User Experience"
author: "Russell Waterhouse"
description: "Tactics, Techniques, and Procedures for a Good User Experience"
tags: ["", ""]
date: 2026-09-30T15:19:01-06:00
draft: true
---

# Techniques for a Good User Experience (UX).

I have tried writing a UX document a whole bunch of times. Hopefully, this one will be the one that I finally get working.

What I’m tackling here:

What makes software with a GUI usable.

What I’m not tackling here:

- Code Style.
- Product Design.
- Design details (like picking a colour scheme, layout hierarchies, etc.)
- In-depth arguments about why I believe these are effective techniques.

This is going to be brief, but very good.

## 1. Every Action the User Takes Should Have Instant Feedback Instantly Close to Where They Took the Action.

After a user clicks a submit button, the button should be greyed out, not
clickable, and a loading spinner should appear beside or below or above the
submit button.

## 2. Every Action the User Takes Should Have Complete Feedback As Soon As Possible Close to Where They Took the Action.

After the submission finishes, either something shows the success, or an error
message that says what went wrong and what to do next is displayed. Again,
beside or below or above the submit button that was clicked.

## 3. The UI Should Be Consistent At All Times.

If one part of your UI says you have three items in a list, and the list only
has two items, that's impermissible.

Two items that refer to the same thing or concept must use the same word to refer to it.

Two buttons that do similar things should look and behave similarly everywhere.

## 4. Invalid Actions Should Be Blocked Before Being Taken.

The "Submit" Button should be greyed out and shouldn't be clickable until the
data being submitted is valid. Invalid actions should explain why they are
invalid. If the data in a form is invalid, a detailed error message explaining
what is invalid and why is shown, and the error message disappears the frame
after the error is corrected.

## 5. The Consequences Of An Action Must Be Obvious Before The Action is Taken.

If an action cannot be trivially undone (destructive actions, writing immutable
data, confirming payment, etc.) the consequences must be made obvious BEFORE
the action is taken.

## 6. Every View Should Have One Obvious Next Step

The user should know immediately when looking at a view what the next step
is that they want to take.

## 7. The Next Navigation Should Always Be Obvious

If the user wants to get to view 3 from view 1, it should be obvious to the
user that clicking the navigation for view 2 gets them closer to view 3, and on 
view 2 it should be obvious that clicking the navigation for view 3 gets them
to their destination.

## 8. Follows Common Practices Where Prudent

Happy path should have some green. Errors are red. An Icon for a hamburger menu
should open a hamburger menu

## 9. Basic Accessibility Is Followed

Colour isn't the only signal, text and icons are used in conjunction. Text is
always legible against the background.

