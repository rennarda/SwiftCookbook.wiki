This property wrapper will automatically save the property's value to user defaults when it changes.

``` swift
@propertyWrapper
struct Defaults<T> {
    var value: T
    let key: String
    let defaults: UserDefaults

    init(initialValue: T, key: String, defaults: UserDefaults = UserDefaults.standard) {
        self.key = key
        self.defaults = defaults
        self.value = initialValue
        defaults.set(initialValue, forKey: key)
        defaults.synchronize()
    }
    
    var wrappedValue: T {
        get {
            defaults.value(forKey: key) as! T
        }
        set {
            defaults.set(newValue, forKey: key)
            defaults.synchronize()
        }
    }
}
```