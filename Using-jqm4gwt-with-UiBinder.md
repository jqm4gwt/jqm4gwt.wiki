Follow the [Getting Started Guide](https://github.com/sksamuel/jqm4gwt/wiki/Getting-Started) and read the [UiBinder Guide](https://developers.google.com/web-toolkit/doc/latest/DevGuideUiBinder).

Define a *.ui.xml template and import the component(s) you'll be using. Using the JQMButton as an example add an entry on the UiBinder tag like this:
`
    xmlns:jqm='urn:import:com.sksamuel.jqm4gwt.button'
`

Later add the component to the page:
`
    <jqm:JQMButton text="Login" ui:field="loginButton"/>
`
So the full LoginPage.ui.xml for our example looks like this:

    <!DOCTYPE ui:UiBinder SYSTEM "http://dl.google.com/gwt/DTD/xhtml.ent">
    <ui:UiBinder xmlns:ui='urn:ui:com.google.gwt.uibinder'
             ui:generateFormat='com.google.gwt.i18n.rebind.format.PropertiesFormat'
             ui:generateKeys='com.google.gwt.i18n.rebind.keygen.MD5KeyGenerator'
             ui:generateLocales='default'
             xmlns:g='urn:import:com.google.gwt.user.client.ui'
             xmlns:jqm='urn:import:com.sksamuel.jqm4gwt.button'>

        <g:HTMLPanel>
            <h1><ui:msg description="LoginTitle">Login</ui:msg></h1>
            <jqm:JQMButton text="Login" ui:field="loginButton"/>
        </g:HTMLPanel>
    </ui:UiBinder>

Now create the class that will accompany the template - this class must extend JQMPage: 

     package example.client.view;
     import com.google.gwt.uibinder.client.UiFactory;
     import com.google.gwt.uibinder.client.UiField;
     import com.sksamuel.jqm4gwt.button.JQMButton;
     import com.sksamuel.jqm4gwt.JQMPage;
      :

     public class LoginPage extends JQMPage {

         @UiField
         public JQMButton loginButton;

         /** Used by UiBinder to instantiate JQMButton - UiBinder likes a nullary constructor, but since 
             JQMButton doesn't have one, we give it an empty String and UiBinder will set the content
             after construction
          */
         @UiFactory
         JQMButton makeJQMButton() { // method name is insignificant
           return new JQMButton("");
         }
         :
     }

You now have jqm4gwt UiBinder components.
