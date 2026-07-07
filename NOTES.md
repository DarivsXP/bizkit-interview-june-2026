# Notes

## Explaining the Fix: No Booking Equipment Under Maintenance
Previously, equipment marked with a `"maintenance"` status could still be selected and booked. I resolved this on the frontend in `index.html` by checking each equipment item's status during list loading: if the item's status is `"maintenance"`, I suffix its name with `(Under Maintenance)` and set its option element to `disabled`. This greys out the option and prevents users from selecting or booking it.

## Double-Booking Bug Failure Example (Task 1)
- Blocked Overlapping Booking: `2026-01-09` to `2026-01-16`

## AI Use and Verification
I used Gemini as a pair programmer to quickly locate files and draft initial logic across all four tasks (like the inclusive date calculations, the interval overlap logic, and auditing UI event listeners). 

To ensure the quality of what I shipped, I didn't trust the AI blindly. I manually audited and tested all suggested code:
- Reviewed every line of code to match project design and best practices.
- Ran manual edge cases for boundary overlaps (e.g., verifying booking `2026-01-09` to `2026-01-16` is blocked).
- Verified the HD Projector is correctly disabled in the UI, and changing dates updates the price instantly.
