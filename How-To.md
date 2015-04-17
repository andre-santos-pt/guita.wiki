#How-To

Describes the necessary steps for using GUITA to trace GUI code of SWT.

##Installation

Install GUITA plugins into Eclipse:
1. fetch the zip file from: https://github.com/andre-santos-pt/guita/releases
2. unzip the archive, into the *dropins* folder of your eclipse installation 

##Bundle dependency

The OSGi bundles which one wants to trace GUI code should have a dependency to:

    org.eclipselabs.guita.uitrace.swt

This will cause the bundle to be instrumented, and it is the only thing that has to be included/excluded in the projects' source.


##Launch configuration

The launch configuration should include the following bundles:

    org.aspectj.runtime
    org.aspectj.weaver
    org.eclipse.equinox.weaving.aspectj

The last bundle should have
    
    Auto-Start = true

Finally, the following VM argument should be included:

    -Dosgi.framework.extensions=org.eclipse.equinox.weaving.hook
