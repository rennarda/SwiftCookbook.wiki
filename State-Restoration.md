 In the App Delegate, implement the following methods and return true where appropriate:

``` swift
func application(_ application: UIApplication, 
            shouldSaveApplicationState coder: NSCoder) -> Bool 

 func application(_ application: UIApplication, 
            shouldRestoreApplicationState coder: NSCoder) -> Bool 
```

Assign restoration ids to all view controllers in the storyboard

Implement the following method to encode data that’s needed to restore the app state later:
```swift
override func encodeRestorableState(with coder: NSCoder) {
   super.encodeRestorableState(with: coder)

...
}
```

Implement the method to restore date from the archive:

```swift
override func decodeRestorableState(with coder: NSCoder) {
   super.decodeRestorableState(with: coder)
```
