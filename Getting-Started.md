Requirements
=============

This page gives a quick start guide on how to use this project to bring together JQuery Mobile and GWT.

We will assume you are familiar with Java and GWT. You do not need to know Javascript because that is the aim of the GWT project (to abstract away Javascript).

We will further assume you have GWT setup on your system and a project already created.

More advanced examples are show in the tutorials area.

Project Setup
=============

A jqm4gwt project is exactly like any other GWT project but with a single added dependency.

Download the latest version from the downloads area and then make that available on the classpath of your GWT project. In Eclipse you would add the jar to your libraries in the build path section. 

If you are using maven with GWT you can add the jar as a dependency. Note: At the time of writing this project is not available on central, so download to your local repo and install the jar there.
(see http://maven.apache.org/plugins/maven-install-plugin/examples/specific-local-repo.html)

Next, you update the gwt.xml file to inherit from jqm4gwt. You do this by adding the following line:

`<inherits name='com.sksamuel.Jqm4gwt' />`

That should be familiar as you will have other inherit statements in there as well.

Next, you must update the page where you host the GWT generated Javascript file to include the JQuery and JQuery mobile libraries. This means adding statements like the following to the head element of your HTML page (see the [JQueryMobile](http://jquerymobile.com/blog/2013/02/20/jquery-mobile-1-3-0-released/#download) page corresponding to the current jqm4gwt version for exact file versions to use here).

	<link rel="stylesheet"
		href="http://code.jquery.com/mobile/1.0b1/jquery.mobile-1.0b1.min.css" />

	<script type="text/javascript" language="javascript">
		window.location.hash = ' ';
	</script>

	<script src="http://code.jquery.com/jquery-1.6.1.min.js"></script>
	<script
		src="http://code.jquery.com/mobile/1.0b1/jquery.mobile-1.0b1.min.js"></script>

As you can see, this is just linking to the libraries on the JQuery server. The interesting part is the little script that removes the location hash. This is required to work around the fact the pages in jqm4gwt are dynamically generated, and if a user refreshes the page, the JQuery Mobile framework will attempt to load a page with the hash value. So we must remove any hash that is there before the pages are loaded. In the future we will look into a better solution.

Finally, in your body element you must add a div

`<div data-role="page" id="start"></div>`

This is because JQuery Mobile will give an error if there is not at least one page initially. 

Your final page should resemble something like the following, where NAME_OF_GWT_MODULE is whatever your gwt.xml is called. 

	<!doctype html>
	<html>
	<head>
	<title>Example Project</title>
	<meta charset="utf-8">
	<meta http-equiv="content-type" content="text/html; charset=UTF-8">
	<meta name="viewport" content="width=device-width, minimum-scale=1, maximum-scale=1">

	<link rel="stylesheet" href="http://code.jquery.com/mobile/1.0b1/jquery.mobile-1.0b1.min.css" />

	<script type="text/javascript" language="javascript">
		window.location.hash = ' ';
	</script>

	<script src="http://code.jquery.com/jquery-1.6.1.min.js"></script>
	<script src="http://code.jquery.com/mobile/1.0b1/jquery.mobile-1.0b1.min.js"></script>

	<script type="text/javascript" language="javascript" src="NAME_OF_GWT_MODULE/NAME_OF_GWT_MODULE.nocache.js"></script>

	</head>
	<body>
	  <div data-role="page" id="start"></div>
	</body>
	</html>

Hello World
=============

Now that the project is setup, we can begin to build a jquery mobile page.

This is just like building a normal page but instead of using the normal GWT widgets, we will use the wrapped JQuery Mobile widgets.

Lets build a Hello World example.

In the JQuery Mobile universe each page is contained in its own <div data-role="page"> element. JQuery Mobile then parses those divs and injects the contents into the visible DOM. 

Normally, outside of GWT, you would make these pages manually, perhaps one in each file. And then you would link between them using the button elements. 

In jqm4gwt we use instead the JQMPage object. To this page object we then add the widgets we require, such as buttons, checkboxes, list views, etc. Just like building a normal GWT app, Swing app, whatever. you can think of the JQMPage object as like a GWT FlowPanel.

It is always easier to understand with a code example. Here is a Hello World page. You can see the rendered page on the examples page at http://jqm4gwt.appspot.com

	public class HelloWorldPage extends JQMPage {
	  public HelloWorldPage() {

	    add(new JQMHeader("Hello world header"));

	    add(new JQMParagraph("Hello world."));

	    add(new JQMFooter("Hello world footer"));
	  }
	}

How do we get to show a page? Well, when you instantiate a new JQMPage object, the page is automatically added to the DOM. Then when you want to show it in place of the current page, we can invoke a method called changePage on the JQMContext helper object.

`HelloWorldPage page = new HelloWorldPage();
JQMContext.changePage(page);`

And that's it, the page will be transitioned to show the hello world example. 

Of course you don't always need to change page by calling changePage(page). In fact, you would not typically do that except to display the first page inside the onModuleLoad() in your entrypoint class.

Normally, you would transition pages by setting the page as the action on a button or a link. Something like the following.

`SomeOtherPage page = new SomeOtherPage ();
JQMButton button = new JQMButton("click me to change page", page);`

And then jqm4gwt will take care of making all the appropriate links.

Further reading
=============

That's all for the quick start guide. It's really very simple to use, and all the widgets are what you would expect them to be called, except prefaced with JQM - eg, JQMList, JQMSlider, JQMTextArea.