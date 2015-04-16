#How-To

Describes the necessary steps for using GUITA to trace GUI code of SWT.

##Installation

Install GUITA plugins into Eclipse.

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
