If you are reading this section is probably because you cannot compile this project.
This happens because the following dependencies are missing: _tincan_ and _ptipc_.

__Tincan__ is not yet available in Maven repositories.
However, the author claims that: "At some point in the future we [plan to make the maven artifacts available via some publicly available repository](https://github.com/RusticiSoftware/TinCanJava/issues/31)".
Let's cross the fingers.

In the meantime, you can install their latest jar in your local maven repository using the following command:

    mvn install:install-file -Dfile=tincan-0.7.0.jar -DgroupId=com.rusticisoftware -DartifactId=tincan -Dversion=0.7.0 -Dpackaging=jar

__Ptipc__ is a Java library made by Cisco to communicate with their Packet Tracer using IPC (Inter-Process Communication).
You [can download the source files](https://www.netacad.com/documents/300006/79854334/Java+IPC+Framework+Linux+source+for+Packet+Tracer+6.0.1.gz/e5d76bdd-a868-4a36-b484-12f0f54a5715) from the [Cisco Networking Academy](https://www.netacad.com) forum (providing you are registered there).

The bad news: I made some changes both in _ptipc's_ _pom.xml_ and source.
While you should be able to adapt the _pom.xml_, I cannot share the changes I made in the code because I do not have the intellectual property of this piece of software.
Hopefully this will change in the future.
In the meantime, you can contact me if you find any related problem.