**Rule for strings with parameters**:


**Common rule**:  
*{key_type}*.*{location}*.*{description}*

**Plural strings**  
{description}.one  
{description}.few  
{description}.many  
{description}.other  

**Key types**:  
* header
* title
* text
* action


Special characters unicode:
*  \u{00A0} - NO-BREAK SPACE
*  \u{feff} - ZERO WIDTH NO-BREAK SPACE


Localization for each module consists of 2 files:
* Localization{ModuleName}
* Localizabl{ModuleName}.strings


**LocalizablExample.strings**:
```strings
// Headers
"header.screen.example" = "Example screen";
"header.section.example" = "Example section";

// Titles
"header.screen.example" = "Example screen";
"header.section.example" = "Example section";

// Texts
"header.screen.example" = "Example screen";
"header.section.example" = "Example section";

// Action Titles
"action.title.location" = "Example screen";
"action.title.location" = "Example section";

// Actions
"action.location.cancel" = "Example screen";
"action.location.apply" = "Example section";

// Format with 1 parameter

// Format with 2 parameters

// Plural
"word.one" = "слово";
"word.few" = "слова";
"word.many" = "слов";
"word.other" = "слов";

```

**LocalizationExample.swift**:
```swift
import Foundation

class LocalizationExample {

    // Name of localizable file
    // LocalizablExample.string
    fileprivate let localizationTable = "LocalizablExample"

}

extension LocalizationExample {

    // MARK: - Alert
    func screenHeaderCaptcha() -> String {
        let value = Localization.localizedString(key: "screen.header.captcha", table: self.localizationTable, comment: nil)
        return value
    }

    func actionTitleVerifyUser() -> String {
        let value = Localization.localizedString(key: "action.title.verify_user", table: self.localizationTable, comment: nil)
        return value
    }

    func textVerifyCaptchaExplanation() -> String {
        let value = Localization.localizedString(key: "text.captcha_verify_needs.explantion", table: self.localizationTable, comment: nil)
        return value
    }

}
```