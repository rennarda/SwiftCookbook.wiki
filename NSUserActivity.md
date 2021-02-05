Easy to add NSUserActivity, but remember you need to hold a strong reference to the activity object:

``` swift
    activity = NSUserActivity(activityType: ActivityType.sectorMap.rawValue)
    activity?.title = "View the \(sector?.name ?? "current") sector"
    activity?.isEligibleForHandoff = true
    activity?.isEligibleForSearch = true
    activity?.becomeCurrent()
```
