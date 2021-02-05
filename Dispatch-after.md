To dispatch work to be performed at a later time, the correct syntax is: 

``` swift
DispatchQueue.main.asyncAfter(deadline: .now() + 0.1) {
    // your code here
}
```

> If adding this to your code makes it work, when before it wouldn't, you probably have deeper issues you need to investigate!