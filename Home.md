Welcome to the blazor-components wiki. Below you can read about Extension and component ideas.

***

## Planned Extensions:
- [x] Blazor WebAssembly browser console log: logs to the Browser's Console window.
- [x] Server hosted Blazor browser console log: logs to the Browser's Console window.
- [X] Browser Storages: reads/writes JSON serialized data to browser storages, with date and optional expiry.
   - [x] Local Storage
   - [x] Session Storage
   - [X] Cookies
- [ ] Browser Cache: reads/writes JSON serialized data to browser cache.
   - [ ] Cache Storage
- [ ] *SEO (Search Engine Optimization) package to simplify HTML Head updates.
- [ ] *Analytics for tracking Blazor app usage (Google)

## Planned UI Components:
- [x] Debounce: delaying onChanged event on HTML inputs:
   - [x] DebounceInput
   - [x] DebounceInputText
   - [x] DebounceTextArea
   - [x] DebounceInputTextArea
- [x] JS common components: 
   - [x] OutsideClickHandler
   - [x] Element extensions
   - [x] Scroll page in list/text/etc.
     - [x] Sticky scroll to page top/end components
   - [x] Focus JS
   - [x] Resize JS
   - [X] Clipboard JS
   - [x] Browser Lang JS
   - [x] GEO JS (Geolocation features, GPS access)
   - [ ] Media JS (Microphone, camera access)
   - [ ] Notification JS (browser supported Notifications API)
   - [x] Head JS
   - [x] Browser time simple: `new Date();`
   - [x] Browser color theme dark/light mode, etc.
- [x] Typeahead input: typeahead input with customizable templated dropdown, multiselect, etc.
   - [x] TypeaheadInput
   - [x] TypeaheadInputText
- [x] Permalink control: navigation service and wrapper to generate <a name=""></a> and scroll to element.
- [x] TimerControl: Wrapper around Timer with: delay, tick, reoccurre (exactNumber|Forewer), ElapsedEvent 
- [x] Loading: 
   - [x] Button: disabled button with customized animation and overlay until a specified Async operation finished.
   - [x] Page: page overlay with loading content
   - [x] Element: overlay wrapper with content and loading content
- [ ] Notifications: UI notification controls
   - [ ] Alert: with title and content, close X button also configurable with TimerControl to auto close
   - [ ] Tooltip: custom tooltip message on elements
   - [ ] Toast notification: with different locations (top-right, bottom, etc) custom content, customization animations, use TimerControl to disappear
- [x] ModalDialog: allows to create modals (popup) with title, content and footer customizable overlay, etc.
- [x] CSS events: JS support for animation and transition events with injectable Services and Component wrapper
  - [x] animation: supports 3 events add/remove
  - [x] transition: CSS supports 1 event add/remove
- [ ] RichTextEditor: Enables Markdown/Html enabled text editor
- [x] Inputs with max length counter: limiting maximum chars for inputs and showing remaining countdown:
   - [x] MaxLengthInput
   - [x] MaxLengthInputText
   - [x] MaxLengthTextarea
   - [x] MaxLengthInputTextArea
- [ ] DateTime inputs:
   - [ ] DateTime picker: input field which renders a customizable calendar control
   - [ ] Time picker: input field with time selector available
- [ ] Dropdown with checkbox list and multiple select.
- [ ] CountryInputs:
   - [ ] Calling Code Picker with Flags: Phone number field with country codes and flags.
   - [ ] Country selector with flags.
   - [ ] US States selector with flags.
- [x] *GDPR Consents: "This site uses cookies" banner and popup with Accept/Reject and value should be stored in browser storage.
   - *[ ] Simple banner at page bottom/top with Accept/Reject
   - *[ ] Overlay with popup with toggles and detailed cookies info
- [ ] *Drag&Drop: support for drag and drop in Blazor.
- [ ] *Color picker: dropdown with color rendered opens a pane with named colors and HUE slider and RGB, Hex color values.
- [X] Toggle:
  - [x] Switch: Razor toggle switch for bool value (circle, rounded, square) CSS background color and could be disabled.
  - [X] Button: Razor toggle button for bool value with customizable Content, CSS background color and could be disabled. 
  - [X] Button Group: Razor container for Toggle Buttons. It allows only 1 Checked button.
- [X] Tab: customizable tab control with multiple tabs and custom content.
- [x] Collapse: 
   - [x] Collapse customizable control with custom content and configurable animation.
   - [x] Collapse Group container for Collapse control to allow only 1 element to collapsed at once.
- [ ] Carousel: component to show images automatically (or manual) sliding, edge or count icon clickable. Support navigation if URLs provided.
- [ ] Image view: single or multi image viewer/(auto)slider. When clicked image should be magnified...
- [ ] MultiImage Uploader: multi select with preview, reordering, edit, delete... Size limit support with image processing (resize, reduce if it is possible)...
- [ ] Ad control: wrap advertisement scripts and HTML elements, etc.
- [x] *Maps components: wrapping features to .Net Blazor components which supports: paths, pins, clusters, events, etc.
   - [x] Gmap and Static and JavaScript API maps.
   - [ ] *Bing maps
- [ ] Breadcrumb: breadcrumb navigation service and Link component.
- [ ] Star rating: with 5 stars scalable image with click rating, supports half star, etc.
- [ ] Search textbox: with "magnifier" icon and "x" to clear text, "collapse" on hover etc. (Potentially can be generic input with icon, etc. and themeable as Search)
***

### Known problems and potential improvements:
- [x] Server hosted Blazor browser console log: it does not work with JS, should be open a SignalR channel and receive all logs from server.
- [ ] Debounce: Timer code is written in 3 times since Component cannot inherit from 2 base classes. Potential idea to create 1 base component with RenderFrangement as input/inputText, etc.
- [ ] MaxLenght: Logic is written in 3 times since Component cannot inherit from 2 base classes.
- [x] Loading:
  - [x] Set/Reset might be better to set with public property as a Parameter. Deprecate public methods to avoid using of @ref=""
- [x] ModalDialog: 
  - [x] Animate: has some problems it is CSS property and timer is not correct
  - [x] Focus: refocusing previous element only works with Id. see: https://github.com/dotnet/aspnetcore/issues/26496
  - [ ] ~~Open/Close might be better to set with public property as a Parameter. Deprecate public methods to avoid using of @ref=""~~
- [x] Typeahead:
  - [ ] Should support Multiselect
  - [ ] Code behind code is duplicated https://github.com/dotnet/aspnetcore/issues/27218
- [x] Permalink control:
  - [ ] Link icon should have Tooltip to show "Copy link"
- [X] Toggle:
  - [ ] Switch and Button should have Tooltip support.
- [X] Toggle:
  - [ ] Tabs should have Tooltip support.

**\* Currently in progress**