# [Bug] Cleanup: Bursts & series counts series that the list never shows

## Description
The Bursts & series page says "5 series · could free 71.4 KiB" but shows "Nothing left to review here."

**Steps**
1. Have photos taken within 2 seconds of each other that do not look alike.
2. Open Utilities → Cleanup. The Bursts & series card says "up to 5".
3. Open it.

**Expected:** the number of series and the size to free match what can be reviewed.
**Actual:** the header reports 5 series and 71.4 KiB, the list is empty, and "Could still free" on the hub includes that size.

**Cause**
`countBursts` (`server/src/gallery/repositories/cleanup.repository.ts`) groups photos by time (and burst ID) only. The list (`getBurstQueue` in `server/src/gallery/services/cleanup.service.ts`) then drops time-window groups whose visual distance is above `CLEANUP_BURST_CLIP_MAX_DISTANCE`. The count never applies that filter.

The hub card's "up to" wording suggests the count is meant as an upper bound there, but the page header and "Could still free" present it as real.

## Platform
Web (the count comes from the server).

## Additional context
Reproduced on a test library; the code is the same on current `main` (7e99ef5a279).
