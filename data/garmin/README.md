# Garmin running baseline

I wanted to see how well my recent training predicts my pace on the next comparable outdoor run. The target is average pace in seconds per kilometre. These are training runs, so the results don't estimate a 5K race time.

## Files

- [runs.csv](runs.csv) contains 224 runs in recording order. Use `run_id` to join the two running files. It's a sequence number with no calendar meaning.
- [comparable.csv](comparable.csv) contains the 78 runs marked `comparable` and the training history available before each one. The first 32 form the initial sample. The remaining 46 are in the evaluation set.
- [recovery_summary.csv](recovery_summary.csv) gives one median per metric across all observed weeks. Each week counts once. Sleep duration is the weekly average minutes per night, and sleep score is in Garmin points.

The public data omits calendar dates, start times, activity titles, routes, locations and device identifiers. Only the summary includes resting heart rate and sleep. The running records still contain individual exercise heart rates and are ordered, so they should be treated as personal data.

## Cleaning and selection

I started with 228 runs, including track and treadmill workouts. I converted track distances from metres to kilometres. Four pairs of activities overlapped by more than 10 seconds based on the recorded start and timer duration. I kept the longer duration in each pair for training volume and flagged it with `overlap_flag`. Neither run in an overlapping pair qualified for the pace comparison.

I used these filters for the comparison group.

- Activity type is Running, distance is 3–8 km, average heart rate is 165–180 bpm and ascent is at most 12 m/km.
- Pace is 200–550 s/km. Elapsed time is at least timer duration minus one second and at most 105% of timer duration. Moving time is 95–101% of timer duration.

The heart rate range defines a comparison group for this dataset. It isn't a training recommendation. The filters reduce differences in terrain and pauses but can't control for weather or workout goals.

## Columns and evaluation

In `runs.csv`, `duration_s` measures timer time, `elapsed_s` includes pauses, and `moving_s` is Garmin's estimate of time moving. Pace and grade-adjusted pace are seconds per kilometre. Blank cells indicate unavailable values. Some runs have inconsistent timing fields. They count towards logged volume but fail the comparison filters.

In `comparable.csv`, the 7d and 28d columns use complete days before the target run. They cover all retained runs, including treadmill and track workouts. Minutes are summed timer durations. Heart rates are weighted by duration. A window without recorded runs gets zero minutes and a blank heart rate. Missing activity records may understate training. The windows were computed before removing timestamps.

For each evaluation row, fit a linear regression with an intercept to earlier rows only. Use `minutes_7d`, `minutes_28d` and `prior3_pace_s_per_km` to predict `pace_s_per_km`. The last predictor is the median pace of up to three preceding comparable runs. Skip the first row for this model because it has no prior pace. Refit after each prediction. Do not use the target run's heart rate or duration as predictors.

Across 46 predictions, the mean absolute error was 21.7 s/km, compared with 23.8 s/km for the recent median alone. The small difference is uncertain, and I used the same evaluation period to compare several models.
