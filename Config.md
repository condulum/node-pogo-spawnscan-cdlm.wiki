# General Configuration

## `travelling_speed` - Default: `10`

The speed that an account should travel at in metres per second (m/s).

The default value is 10m/s. This is calculated from what people reported as "36km/h". 

TODO: Will add a new function that picks an account from the worker pool and test for the top speed limit. It should disable that account should it ever encounter a captcha / 0 catchable for n period of time.

## `rounds_to_scan` - Default: `6`

The number of rounds that the scanner will scan a spawn point for. Default value 6 is taken from TBTerra's spawnScan, which the scanner will scan the spawn point for 6 times in a period of time.

## `predict_time` - Default: `true` 

This flag currently (as of 2016-11-23), serves no purpose. However, in future release, the function predict_time may be implemented.

The scanner will first scan all the spawn points (scan once per 15 minutes), then once fetched all the spawn points, it will only focus on those spawn points. It will start scanning each spawn point at minute 2, 4, 6, ... and so on. (starting at the moment the program finished rudimental spawn scan.) The program will start calibrating the time range. 

## `time_accuracy` - Default: `2`

In predict_time, the program scans each spawn point at minute 2, 4, 6, ... 

The minute is actually dependent on time_accuracy. For example, if you want to scan at each minute, this config should be set to `1`. Note that the higher accuracy you set, the longer it takes for you to scan each spawn point. (in the scenario of "the number of accounts =/= the number of spawn points" / "the distance from one spawn to another is longer than a certain period of time that an account would not possibly be able to reach it without going off schedule"

It might look confusing, but I will clean up more once this application gets more stable.

## `two_captcha` - Default: `False`

This flag lets user enable auto solving captchas using 2captcha module.

## `two_key` - Default: `""` (Empty)

Put your 2captcha key here if you want to use 2captcha. 