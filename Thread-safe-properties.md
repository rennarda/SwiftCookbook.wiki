Use the following property wrapper to make your properties thread safe:

``` swift
@propertyWrapper struct Safe<T> {
    let lock = NSLock()
    var wrappedValue: T {
        willSet{ lock.lock() }
        didSet { lock.unlock() }
    }
}
```

eg:

``` swift
public class DownloadManager: NSObject, DownloadManagerProtocol {
    public weak var delegate: DownloadManagerDelegate? = nil
    @Safe private var runningTasks: Set<URLSessionTask> = Set()
}
```