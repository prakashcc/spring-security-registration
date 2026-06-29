# pwstrength.js Documentation

## Purpose
Password strength validation library for Bootstrap that provides real-time feedback on password quality through visual indicators, verdicts, and rule-based scoring.

## Key Features
- Password strength scoring based on configurable rules
- Visual feedback via progress bars, verdicts, and error messages
- Bootstrap 2 and 3 support
- Popover integration for error display
- ZXCVBN library support (optional)
- Sequence and repetition detection

## Main Components

### `forbiddenSequences`
Array of common sequences to detect weak passwords:
- Numeric sequences (0-9)
- Alphabetic sequences (a-z)
- Keyboard patterns (qwerty, asdf, etc.)
- Special character sequences

### Validation Rules (`validation` object)
Core validation functions:
- `wordNotEmail()` - Prevents email as password
- `wordLength()` - Scores based on length
- `wordSimilarToUsername()` - Checks username similarity
- `wordTwoCharacterClasses()` - Requires mixed character types
- `wordRepetitions()` - Detects repetitive characters
- `wordSequences()` - Detects forbidden sequences
- `wordLowercase/Uppercase()` - Case requirements
- `wordOneNumber/ThreeNumbers()` - Numeric requirements
- `wordOneSpecialChar/TwoSpecialChar()` - Special character requirements
- `wordUpperLowerCombo()` - Mixed case requirements
- `wordLetterNumberCombo()` - Alphanumeric requirements

### Configuration (`e` object)

**Common Settings:**
```javascript
common.minChar = 6              // Minimum password length
common.usernameField = "#username"
common.zxcvbn = false           // Enable ZXCVBN integration
```

**Rule Scores:**
```javascript
rules.scores = {
  wordNotEmail: -100,
  wordLength: -50,
  wordSimilarToUsername: -100,
  wordLowercase: 1,
  wordUppercase: 3,
  // ... more rules
}
```

**UI Settings:**
```javascript
ui.showProgressBar = true
ui.showPopover = false
ui.showStatus = false
ui.showVerdicts = true
ui.verdicts = ["Weak", "Normal", "Medium", "Strong", "Very Strong"]
ui.scores = [14, 26, 38, 50]  // Threshold scores
```

### UI Functions (`f` object)
- `getContainer()` - Locates UI container element
- `initProgressBar()` - Creates Bootstrap progress bar
- `initVerdict()` - Creates verdict display
- `initErrorList()` - Creates error list
- `initPopover()` - Initializes Bootstrap popover
- `updateProgressBar()` - Updates bar color/width
- `updateVerdict()` - Updates verdict text/class
- `updateErrors()` - Updates error list
- `updateFieldStatus()` - Adds Bootstrap validation classes

## Usage Example

```javascript
// Basic initialization
$('#password').pwstrength({
    ui: {
        showProgressBar: true,
        showVerdictsInsideProgressBar: false
    },
    common: {
        minChar: 8,
        usernameField: "#username"
    }
});

// Custom rules
$('#password').pwstrength({
    rules: {
        activated: {
            wordOneNumber: true,
            wordUppercase: true
        },
        scores: {
            wordOneNumber: 5,
            wordUppercase: 10
        }
    },
    ui: {
        verdicts: ["Too Weak", "Weak", "OK", "Good", "Great"]
    }
});
```

## Dependencies
- **jQuery** - Required for DOM manipulation and plugin structure
- **Bootstrap 2/3** - For styling progress bars and form validation classes
- **JSDOM** (optional) - For Node.js environments
- **ZXCVBN** (optional) - Enhanced password strength estimation

## Exports
- **Module**: Exports as CommonJS module if available (`module.exports = b`)
- **Global**: Attaches to jQuery as plugin method when in browser

## License
Dual licensed under GPLv3 & MIT License