Easily work out how old someone is given their date of birth: 

``` swift
let dob = Date(timeIntervalSince1970: 133440124)

Calendar.current.dateComponents([.year], from: dob, to: Date()).year!
```

..or how many years ago some event occurred