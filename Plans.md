What's planned for 0.6

Right now, the biggest plan is to enable some kind of history management. At the moment coming back to a GWT rendered jQuery mobile page means starting from the base page of the entry point. This is because the pages are dynamically generated and as such won't be in the DOM on first load, so jquery cannot navigate to them.

For the next release we plan to add some major new features to support history.

The current thinking is one of two options:

Firstly is that pages can be tagged with an annotation that means they will be loaded at load time, so that jquery mobile can find them and navigate to them.

The other alternative would be that a callback class is invoked with the value of the hash and that user code could decide what to do (render, ignore...). This would be similar to the way the AppActivityMapper? works in standard GWT "places history".

The addition of the "create" event will mean much better programmatic control over the widget set

Release 0.7 is reserved for bug fixes and incremental updates.

Release 0.8, by this time we expect the jQuery mobile API to be locked down and so ours will be too. We will also aim to support new features added between now and that release.