Welcome to the blazor-components wiki!

Extensions:
* Blazor WebAssembly browser console log:
* Server hosted Blazor browser console log:
* Browser store: reads writes JSON serialized data to browser store.

UI Components:
* Debounce.Input: delaying onChanged event on HTML inputs:
   * DebounceInput
   * DebounceInputText
   * DebounceTextArea
   * DebounceInputTextArea
* TimerControl: Wrapper around Timer with: delay, tick, reoccurre (exactNumber|Forewer), ElapsedEvent 
* Loading: 
   * Button: disabled button with customized animation until a specified Async operation finished.
   * Layout: page overlay with loading content
* Notifications: UI notification controls
   * Alert with title and content, close X button also configurable with TimerControl to auto close
   * Toast notification with different locations (top-right, bottom, etc) custom content, customization animations, use TimerControl to disappear
* ModalDialog: allows to create modals (popup) with title and context
* ReachTextEditor: Enables Markdown/Html enabled text editor
* CalendarControl: Renders a calendar control
* MultiImageUploader: (might implemented by Blazor team)
* Country Calling Code Picker with Flags: Phone number field with country codes and flags.
* This site uses cookies: bottom banner with Accept/Reject and value should be stored in browser storage, also posted to server...