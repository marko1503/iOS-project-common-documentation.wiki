Unit test stucture:
* instance — объект класса, который мы тестируем
* объявления МОКов, которые нужны для тестирования
* корректные/некорректные входящие данные и ожидаемые результаты

Example:
```swift
import XCTest
@testable import Project

class ObjectTests: XCTestCase {

    // Test object
    var instance: TestObject!

    // Dependecies

    // Correct data

    // Failure data 

    override func setUp() {
        super.setUp()        
    }

    // Tests
    func exampleTest() {
        // given: initilal data
        // when: action
        // than: check result
    }
    // Tests

}
```