### 2.0.2
- [x] add tvos and watchos into podspec
- [x] change logo
- [x] use protocol extension to remove some code on `PreferenceType` and allow to create custom one without implementing all the methods

### 2.0.3
- [x] operator or subscript to archive/convert object
- [x] `PreferencesController` to allow binding on all `PreferencesType` (inspired from `NSUserDefaultsController`) for OSX
- [x] any object could conform to `PreferencesType` by extending `ReflectingPreferences`

### 2.0.4
- [x] NSBundle and application informations
- [x] Carthage

### 2.0.5
- [x] Collection adapter : Element of collection, using closure, must be able to return a key and a value

### 2???
- [ ] add example projects to close #3

### 2.1.0
- [ ] change `func dictionary()` to `var` ?
- [ ] add dependency on https://github.com/phimage/Arithmosophi