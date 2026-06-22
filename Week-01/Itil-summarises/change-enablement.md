PRACTICE 3: CHANGE ENABLEMENT

What is it?

This is about making sure any change to systems : software updates, server config changes, new installs, is checked and approved before going live, 
so it doesn't accidentally break something else. 

Changes get sorted into three types: 
standard (routine, pre-approved, low risk), 
normal (needs review and scheduling) and
emergency (urgent, fast-tracked because of a security issue or major incident).

Why it matters?

A lot of outages happen because someone pushed a change without testing it properly or without checking if it conflicts with something else. 
This practice exists to stop IT from breaking things while trying to fix or improve them.

What goes wrong without it?

-Changes go live at random times without warning anyone, 
-conflicts happen between teams, 
-no one tests before deploying, 
-There's no plan to undo it if it fails. Things break and nobody can explain why because there's no record of what changed.

Real example:

If AWWDA upgrades their database software without going through change enablement, someone could do it on an afternoon, and
it turns out incompatible with payroll, and payroll crashes mid-process. With change enablement, that upgrade gets tested first, 
scheduled for a quiet time like a Saturday and everyone affected is told in advance.