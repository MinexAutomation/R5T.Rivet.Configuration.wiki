Allows a program to determine if it is running on a development machine.

This is accomplished by determining if the name of the currently executing machine is in a list of development machine names loaded from a (text) file. The name of the currently executing machine should come from Utilities.MachineName, which is based on Environment.MachineName but allows for customization via indirection on the resulting value.

The location of the development machine names list is in Rivet-Secrets directory. However, the location of the secrets directory is dependent on whether the machine is a development machine. How can the location of the secrets directory containing the file needed to determine whether the current machine is a development machine depend on whether the current machine is a development machine?!

This difficulty is resolved by testing both the development and non-development secrets locations (with priority in order of testing given to non-development, a.k.a. production, for speed in production). If a file is found in the non-development secrets location, that file is used, else if a file is found in the development secrets location, that file is used, and finally if neither secrets location exists or contains a file with the expected name, then the machine is not a development machine.

Basically, a machine is only a development machine if effort is explicitly taken to setup the machine as a development machine.

The development secrets location is in Dropbox such that all development machines can share the same development machine names list file. This makes it easier to keep the list up-to-date.