#How-To

Describes the necessary steps for using GUITA to trace GUI code of SWT.

##Installation

Install GUITA plugins into Eclipse:
1. fetch the zip file from: https://github.com/andre-santos-pt/guita/releases
2. unzip the archive, into the *dropins* folder of your eclipse installation 


## GUITA view

The plugin contributes with a view to the workbench. When the view is activated the socket port number 1974 is opened for receiving trace requests from the running application.

![GUITA view](https://cloud.githubusercontent.com/assets/11671748/7252753/b9174e42-e82f-11e4-81e2-e08ee86e9d0b.png)

##Project setup

In each bundle that we want to trace we should include a dependency to the following bundle:

    org.eclipselabs.guita.uitrace.swt

This will cause the bundle to be instrumented, and it is the only thing that has to be included/excluded in the projects' source.


##Launch configuration

The launch configuration should include the following bundles:

    org.aspectj.runtime
    org.aspectj.weaver
    org.eclipse.equinox.weaving.aspectj

and the last bundle should have
    
    Auto-Start = true

Finally, the following VM argument should be included in the launch configuration:

    -Dosgi.framework.extensions=org.eclipse.equinox.weaving.hook

When the application is launched a message "GUITA: GUI Trace Active" should appear in the console, and this means that the program was successfully instrumented and that its SWT widgets should be able to be traced.

##Request tracing

**Widget trace:** click on the widget while pressing the **ALT key**. 

**Parent widget trace:** click on the widget while pressing **ALT+SHIFT keys** (this will trace the parent of the widget that was clicked)


