#jQuery 
 * [jQuery](http://jquery.com/)
 * [jQuery UI](http://jqueryui.com//)
 * [jQuery Mobile](http://jquerymobile.com/)
 * [jQuery Unit Testing](http://qunitjs.com/)

##jQuery
 * Core
   <table>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">jQuery()</a></td><td>
Return a collection of matched elements either found in the DOM based on passed argument(s) or created by passing an HTML string.</td></tr>
     <tr><td>jQuery.holdReady()</td><td>
Holds or releases the execution of jQuery’s ready event.</td></tr>
     <tr><td>jQuery.noConflict()</td><td>
Relinquish jQuery’s control of the $ variable.</td></tr>
     <tr><td>jQuery.when()</td><td>
Provides a way to execute callback functions based on one or more objects, usually Deferred objects that represent asynchronous events.</td></tr>
   </table>

 * Attribute
   <table>
     <tr><td><a href="" target="_top">.html()</a></td><td>
Get the HTML contents of the first element in the set of matched elements or set the HTML contents of every matched element.</td></tr>

     <tr><td><a href="" target="_top">.attr()</a></td><td>
Get the value of an attribute for the first element in the set of matched elements or set one or more attributes for every matched element.</td></tr>
     <tr><td><a href="" target="_top">.val()</a></td><td>
Get the current value of the first element in the set of matched elements or set the value of every matched element.</td></tr>
     <tr><td><a href="" target="_top">.removeAttr()</a></td><td>
Remove an attribute from each element in the set of matched elements.</td></tr>

     <tr><td><a href="" target="_top">.prop()</a></td><td>
Get the value of a property for the first element in the set of matched elements or set one or more properties for every matched element.</td></tr>
     <tr><td><a href="" target="_top">.removeProp()</a></td><td>
Remove a property for the set of matched elements.</td></tr>
</table>

 * Data
   <table>
     <tr><td><a href="" target="_top">jQuery.data()</a></td><td>
Store arbitrary data associated with the specified element and/or return the value that was set.</td></tr>
     <tr><td><a href="" target="_top">jQuery.hasData()</a></td><td>
Determine whether an element has any jQuery data associated with it.</td></tr>
     <tr><td><a href="" target="_top">jQuery.removeData()</a></td><td>
Remove a previously-stored piece of data.</td></tr>
     <tr><td><a href="" target="_top">jQuery.dequeue()</a></td><td>
Execute the next function on the queue for the matched element.</td></tr>
     <tr><td><a href="" target="_top">jQuery.queue()</a></td><td>
Show or manipulate the queue of functions to be executed on the matched element.</td></tr>

     <tr><td><a href="" target="_top">.clearQueue()</a></td><td>
Remove from the queue all items that have not yet been run.</td></tr>
     <tr><td><a href="" target="_top">.dequeue()</a></td><td>
Execute the next function on the queue for the matched elements.</td></tr>
     <tr><td><a href="" target="_top">.queue()</a></td><td>
Show or manipulate the queue of functions to be executed on the matched elements.</td></tr>

     <tr><td><a href="" target="_top">.data()</a></td><td>
Store arbitrary data associated with the matched elements or return the value at the named data store for the first element in the set of matched elements.</td></tr>
     <tr><td><a href="" target="_top">.removeData()</a></td><td>
Remove a previously-stored piece of data.</td></tr>
</table>

 * Binding
<table>
     <tr><td><a href="" target="_top">jQuery.proxy()</a></td><td>
Takes a function and returns a new one that will always have a particular context.</td></tr>

     <tr><td><a href="" target="_top">.bind()</a></td><td>
Attach a handler to an event for the elements.</td></tr>
     <tr><td><a href="" target="_top">.unbind()</a></td><td>
Remove a previously-attached event handler from the elements.</td></tr>
     <tr><td><a href="" target="_top">.delegate()</a></td><td>
Attach a handler to one or more events for all elements that match the selector, now or in the future, based on a specific set of root elements.</td></tr>
     <tr><td><a href="" target="_top">.undelegate()</a></td><td>
Remove a handler from the event for all elements which match the current selector, based upon a specific set of root elements.</td></tr>

     <tr><td><a href="" target="_top">.die()</a></td><td>
Remove event handlers previously attached using .live() from the elements.</td></tr>
     <tr><td><a href="" target="_top">.live()</a></td><td>
Attach an event handler for all elements which match the current selector, now and in the future.</td></tr>
     <tr><td><a href="" target="_top">.off()</a></td><td>
Remove an event handler.</td></tr>
     <tr><td><a href="" target="_top">.on()</a></td><td>
Attach an event handler function for one or more events to the selected elements.</td></tr>
     <tr><td><a href="" target="_top">.one()</a></td><td>
Attach a handler to an event for the elements. The handler is executed at most once per element per event type.</td></tr>

     <tr><td><a href="" target="_top">.trigger()</a></td><td>
Execute all handlers and behaviors attached to the matched elements for the given event type.</td></tr>
     <tr><td><a href="" target="_top">.triggerHandler()</a></td><td>
Execute all handlers attached to an element for an event.</td></tr>
<table>

 * Event    
    * Event Object
<table>
     <tr><td><a href="" target="_top">event.target</a></td><td>
The DOM element that initiated the event.</td></tr>
     <tr><td><a href="" target="_top">event.currentTarget</a></td><td>
The current DOM element within the event bubbling phase.</td></tr>
     <tr><td><a href="" target="_top">event.delegateTarget</a></td><td>
The element where the currently-called jQuery event handler was attached.</td></tr>
     <tr><td><a href="" target="_top">event.relatedTarget</a></td><td>
The other DOM element involved in the event, if any.</td></tr>
     <tr><td><a href="" target="_top">event.data</a></td><td>
An optional object of data passed to an event method when the current executing handler is bound.</td></tr>
     <tr><td><a href="" target="_top">event.metaKey</a></td><td>
Indicates whether the META key was pressed when the event fired.</td></tr>
     <tr><td><a href="" target="_top">event.namespace</a></td><td>
The namespace specified when the event was triggered.</td></tr>
     <tr><td><a href="" target="_top">event.pageX</a></td><td>
The mouse position relative to the left edge of the document.</td></tr>
     <tr><td><a href="" target="_top">event.pageY</a></td><td>
The mouse position relative to the top edge of the document.</td></tr>
     <tr><td><a href="" target="_top">event.result</a></td><td>
The last value returned by an event handler that was triggered by this event, unless the value was undefined.</td></tr>
     <tr><td><a href="" target="_top">event.timeStamp</a></td><td>
The difference in milliseconds between the time the browser created the event and January 1, 1970.</td></tr>
     <tr><td><a href="" target="_top">event.type</a></td><td>
Describes the nature of the event.</td></tr>
     <tr><td><a href="" target="_top">event.which</a></td><td>
For key or mouse events, this property indicates the specific key or button that was pressed.</td></tr>

     <tr><td><a href="" target="_top">event.preventDefault()</a></td><td>
If this method is called, the default action of the event will not be triggered.</td></tr>
     <tr><td><a href="" target="_top">event.stopImmediatePropagation()</a></td><td>
Keeps the rest of the handlers from being executed and prevents the event from bubbling up the DOM tree.
     <tr><td><a href="" target="_top">event.stopPropagation()</a></td><td>
Prevents the event from bubbling up the DOM tree, preventing any parent handlers from being notified of the event.</td></tr>
     <tr><td><a href="" target="_top">event.isDefaultPrevented()</a></td><td>
Returns whether event.preventDefault() was ever called on this event object.</td></tr>
     <tr><td><a href="" target="_top">event.isImmediatePropagationStopped()</a></td><td>
Returns whether event.stopImmediatePropagation() was ever called on this event object.</td></tr>
     <tr><td><a href="" target="_top">event.isPropagationStopped()</a></td><td>
Returns whether event.stopPropagation() was ever called on this event object.</td></tr>

</table>

    * Document Loading Events
<table>
     <tr><td><a href="" target="_top">.load()</a></td><td>
Bind an event handler to the “load” JavaScript event.</td></tr>
     <tr><td><a href="" target="_top">.ready()</a></td><td>
Specify a function to execute when the DOM is fully loaded.</td></tr>
     <tr><td><a href="" target="_top">.unload()</a></td><td>
Bind an event handler to the “unload” JavaScript event.</td></tr>
</table>

    * Form Events
<table>
     <tr><td><a href="" target="_top">.blur()</a></td><td>
Bind an event handler to the “blur” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.change()</a></td><td>
Bind an event handler to the “change” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.focus()</a></td><td>
Bind an event handler to the “focus” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.focusin()</a></td><td>
Bind an event handler to the “focusin” event.</td></tr>
     <tr><td><a href="" target="_top">.focusout()</a></td><td>
Bind an event handler to the “focusout” JavaScript event.</td></tr>
     <tr><td><a href="" target="_top">.select()</a></td><td>
Bind an event handler to the “select” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.submit()</a></td><td>
Bind an event handler to the “submit” JavaScript event, or trigger that event on an element.</td></tr>
</table>

    * Keyboard Events
<table>
     <tr><td><a href="" target="_top">.keydown()</a></td><td>
Bind an event handler to the “keydown” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.keypress()</a></td><td>
Bind an event handler to the “keypress” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.keyup()</a></td><td>
Bind an event handler to the “keyup” JavaScript event, or trigger that event on an element.</td></tr>
</table>
    * Mouse Events
<table>
     <tr><td><a href="" target="_top">.click()</a></td><td>
Bind an event handler to the “click” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.dblclick()</a></td><td>
Bind an event handler to the “dblclick” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.hover()</a></td><td>
Bind one or two handlers to the matched elements, to be executed when the mouse pointer enters and leaves the elements.</td></tr>
     <tr><td><a href="" target="_top">.mousedown()</a></td><td>
Bind an event handler to the “mousedown” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.mouseenter()</a></td><td>
Bind an event handler to be fired when the mouse enters an element, or trigger that handler on an element.</td></tr>
     <tr><td><a href="" target="_top">.mouseleave()</a></td><td>
Bind an event handler to be fired when the mouse leaves an element, or trigger that handler on an element.</td></tr>
     <tr><td><a href="" target="_top">.mousemove()</a></td><td>
Bind an event handler to the “mousemove” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.mouseout()</a></td><td>
Bind an event handler to the “mouseout” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.mouseover()</a></td><td>
Bind an event handler to the “mouseover” JavaScript event, or trigger that event on an element.</td></tr>
     <tr><td><a href="" target="_top">.mouseup()</a></td><td>
Bind an event handler to the “mouseup” JavaScript event, or trigger that event on an element.</td></tr>

     <tr><td><a href="" target="_top">.toggle()</a></td><td>
Bind two or more handlers to the matched elements, to be executed on alternate clicks.</td></tr>
</table>

 * DOM

 * CSS
<table>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.css()</a></td><td>
Get the value of a computed style property for the first element in the set of matched elements or set one or more CSS properties for every matched element.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">jQuery.cssHooks</a></td><td>
Hook directly into jQuery to override how particular CSS properties are retrieved or set, normalize CSS property naming, or create custom properties.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">jQuery.cssNumber</a></td><td>
An object containing all CSS properties that may be used without a unit. The .css() method uses this object to see if it may append px to unitless values.</td></tr>

     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.addClass()</a></td><td>
Adds the specified class(es) to each element in the set of matched elements.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.removeClass()</a></td><td>
Remove a single class, multiple classes, or all classes from each element in the set of matched elements.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.hasClass()</a></td><td>
Determine whether any of the matched elements are assigned the given class.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.toggleClass()</a></td><td>
Add or remove one or more classes from each element in the set of matched elements, depending on either the class’s presence or the value of the state argument.</td></tr>

     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.offset()</a></td><td>
Get the current coordinates of the first element, or set the coordinates of every element, in the set of matched elements, relative to the document.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.position()</a></td><td>
Get the current coordinates of the first element in the set of matched elements, relative to the offset parent.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.height()</a></td><td>
Get the current computed height for the first element in the set of matched elements or set the height of every matched element.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.width()</a></td><td>
Get the current computed width for the first element in the set of matched elements or set the width of every matched element.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.innerHeight()</a></td><td>
Get the current computed inner height (including padding but not border) for the first element in the set of matched elements or set the inner height of every matched element.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.innerWidth()</a></td><td>
Get the current computed inner width (including padding but not border) for the first element in the set of matched elements or set the inner width of every matched element.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.outerHeight()</a></td><td>
Get the current computed height for the first element in the set of matched elements, including padding, border, and optionally margin. Returns a number (without “px”) representation of the value or null if called on an empty set of elements.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.outerWidth()</a></td><td>
Get the current computed width for the first element in the set of matched elements, including padding and border.</td></tr>

     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.scrollLeft()</a></td><td>
Get the current horizontal position of the scroll bar for the first element in the set of matched elements or set the horizontal position of the scroll bar for every matched element.</td></tr>
     <tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.scrollTop()</a></td><td>
Get the current vertical position of the scroll bar for the first element in the set of matched elements or set the vertical position of the scroll bar for every matched element.</td></tr>

</table>

 * Callback Object
<table>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">jQuery.Callbacks()</a></td><td>
A multi-purpose callbacks list object that provides a powerful way to manage callback lists.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.add()</a></td><td>
Add a callback or a collection of callbacks to a callback list.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.remove()</a></td><td>
Remove a callback or a collection of callbacks from a callback list.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.disable()</a></td><td>
Disable a callback list from doing anything more.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.lock()</a></td><td>
Lock a callback list in its current state.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.locked()</a></td><td>
Determine if the callbacks list has been locked.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.fire()</a></td><td>
Call all of the callbacks with the given arguments.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.fireWith()</a></td><td>
Call all callbacks in a list with the given context and arguments.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.disabled()</a></td><td>
Determine if the callbacks list has been disabled.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.empty()</a></td><td>
Remove all of the callbacks from a list.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.fired()</a></td><td>
Determine if the callbacks have already been called at least once.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">callbacks.has()</a></td><td>
Determine whether or not the list has any callbacks attached. If a callback is provided as an argument, determine whether it is in a list.</td></tr>
<table>

 * Deferred Object
<table>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">jQuery.Deferred()</a></td><td>
A factory function that returns a chainable utility object with methods to register multiple callbacks into callback queues, invoke callback queues, and relay the success or failure state of any synchronous or asynchronous function.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">jQuery.when()</a></td><td>
Provides a way to execute callback functions based on one or more objects, usually Deferred objects that represent asynchronous events.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">.promise()</a></td><td>
Return a Promise object to observe when all actions of a certain type bound to the collection, queued or not, have finished.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.always()</a></td><td>
Add handlers to be called when the Deferred object is either resolved or rejected.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.done()</a></td><td>
Add handlers to be called when the Deferred object is resolved.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.fail()</a></td><td>
Add handlers to be called when the Deferred object is rejected.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.progress()</a></td><td>
Add handlers to be called when the Deferred object generates progress notifications.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.then()</a></td><td>
Add handlers to be called when the Deferred object is resolved, rejected, or still in progress.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.notify()</a></td><td>
Call the progressCallbacks on a Deferred object with the given args.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.notifyWith()</a></td><td>
Call the progressCallbacks on a Deferred object with the given context and args.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.reject()</a></td><td>
Reject a Deferred object and call any failCallbacks with the given args.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.rejectWith()</a></td><td>
Reject a Deferred object and call any failCallbacks with the given context and args.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.resolve()</a></td><td>
Resolve a Deferred object and call any doneCallbacks with the given args.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.resolveWith()</a></td><td>
Resolve a Deferred object and call any doneCallbacks with the given context and args.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.isRejected()</a></td><td>
Determine whether a Deferred object has been rejected.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.isResolved()</a></td><td>
Determine whether a Deferred object has been resolved.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.pipe()</a></td><td>
Utility method to filter and/or chain Deferreds.</td></tr>

<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.promise()</a></td><td>
Return a Deferred’s Promise object.</td></tr>
<tr><td><a href="http://api.jquery.com/jQuery/" target="_top">deferred.state()</a></td><td>
Determine the current state of a Deferred object.</td></tr>
</table>

 * Ajax
<table>
     <tr><td><a href="" target="_top">.ajaxComplete()</a></td><td>
Register a handler to be called when Ajax requests complete. This is an AjaxEvent.</td></tr>
     <tr><td><a href="" target="_top">.ajaxError()</a></td><td>
Register a handler to be called when Ajax requests complete with an error. This is an Ajax Event.</td></tr>
     <tr><td><a href="" target="_top">.ajaxSend()</a></td><td>
Attach a function to be executed before an Ajax request is sent. This is an Ajax Event.</td></tr>
     <tr><td><a href="" target="_top">.ajaxStart()</a></td><td>
Register a handler to be called when the first Ajax request begins. This is an Ajax Event.</td></tr>
     <tr><td><a href="" target="_top">.ajaxStop()</a></td><td>
Register a handler to be called when all Ajax requests have completed. This is an Ajax Event.</td></tr>
     <tr><td><a href="" target="_top">.ajaxSuccess()</a></td><td>
Attach a function to be executed whenever an Ajax request completes successfully. This is an Ajax Event.</td></tr>

     <tr><td><a href="" target="_top">jQuery.ajaxPrefilter()</a></td><td>
Handle custom Ajax options or modify existing options before each request is sent and before they are processed by $.ajax().</td></tr>
     <tr><td><a href="" target="_top">jQuery.ajaxSetup()</a></td><td>
Set default values for future Ajax requests. Its use is not recommended.</td></tr>
     <tr><td><a href="" target="_top">jQuery.ajaxTransport()</a></td><td>
Creates an object that handles the actual transmission of Ajax data.</td></tr>
     <tr><td><a href="" target="_top">jQuery.ajax()</a></td><td>
Perform an asynchronous HTTP (Ajax) request.</td></tr>
     <tr><td><a href="" target="_top">jQuery.get()</a></td><td>
Load data from the server using a HTTP GET request.</td></tr>
     <tr><td><a href="" target="_top">jQuery.getJSON()</a></td><td>
Load JSON-encoded data from the server using a GET HTTP request.</td></tr>
     <tr><td><a href="" target="_top">jQuery.getScript()</a></td><td>
Load a JavaScript file from the server using a GET HTTP request, then execute it.</td></tr>
     <tr><td><a href="" target="_top">jQuery.post()</a></td><td>
Load data from the server using a HTTP POST request.</td></tr>
     <tr><td><a href="" target="_top">jQuery.param()</a></td><td>
Create a serialized representation of an array, a plain object, or a jQuery object suitable for use in a URL query string or Ajax request. In case a jQuery object is passed, it should contain input elements with name/value properties.</td></tr>

     <tr><td><a href="" target="_top">.load()</a></td><td>
Load data from the server and place the returned HTML into the matched element.</td></tr>
     <tr><td><a href="" target="_top">.serialize()</a></td><td>
Encode a set of form elements as a string for submission.</td></tr>
     <tr><td><a href="" target="_top">.serializeArray()</a></td><td>
Encode a set of form elements as an array of names and values.</td></tr>

<table>

 * Selector
##jQuery UI


