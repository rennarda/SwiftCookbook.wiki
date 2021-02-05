Use a `DispatchWorkItem` to create a block that you can then cancel if you decide you don't want to run it. 

For instance, if you want to call an API as the user is typing, you don't want to repeatedly call it every time they type a character. Instead, prepare a work item to make the API request, dispatch it after a short delay, and cancel it if the user types any more characters. eg: 

``` swift 
    private var apiQueue = DispatchQueue(label: "APIQueue", qos: .userInitiated)
    private var apiWorkItem: DispatchWorkItem? = nil

   func getHashtagCompletions(for hashTagString: String, completion: @escaping ([HashTag]) -> Void) {
        apiWorkItem?.cancel()
        apiWorkItem = DispatchWorkItem() { [weak self] in
            self?.dataSource.apiClient?.getHashTagCompletions(searchTerm: hashTagString) { result in
                switch result {
                    case .success(let hashTagResult):
                        completion(hashTagResult.tags)
                    case .failure(let error):
                        completion([])
                }
            }
        }
        apiQueue.asyncAfter(deadline: .now() + 0.5, execute: apiWorkItem!)
    }

```



<#T##DispatchTime#>) {
        <#code#>