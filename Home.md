Privileges determine the type of system operations that a process can perform.

Process Privileges is a set of extension methods, written in C#, for System.Diagnostics.Process. It implements the functionality necessary to query, enable, disable or remove privileges on a process.

The following extension methods are offered:

*     DisablePrivilege - Disables the specified privilege on a process.
*     EnablePrivilege - Enables the specified privilege on a process.
*     GetAccessTokenHandle - Gets an access token handle for a process.
*     GetPrivilegeAttributes - Gets the attributes for a privilege on a process.
*     GetPrivilegeState - Gets the state of a privilege.
*     GetPrivileges - Gets the privileges and associated attributes from a process.
*     RemovePrivilege - Removes the specified privilege from a process.


In addition, a privilege enabler class is offered that enables privileges on a process in a safe way, ensuring that they are returned to their original state when an operation that requires a privilege completes.

Background

For more information on privileges, see:

Privileges
http://msdn.microsoft.com/en-us/library/aa379306.aspx

Privilege Constants
http://msdn.microsoft.com/en-us/library/bb530716.aspx

Guidance

Enabling a privilege allows a process to perform system-level actions that it could not previously.

Before enabling a privilege, many potentially dangerous, thoroughly verify that functions or operations in your code actually require them.

It is not normally appropriate to hold privileges that you enable for the lifetime of a process. Use sparingly; enable when needed, disable when not.

**Example 1: Safely Enabling a Privilege**

```C#
using System;
using System.Diagnostics;
using ProcessPrivileges;

internal static class PrivilegeEnablerExample
{
    public static void Main()
    {
        Process process = Process.GetCurrentProcess();

        using (new PrivilegeEnabler(process, Privilege.TakeOwnership))
        {
            // Privilege is enabled within the using block.
            Console.WriteLine(
                "{0} => {1}",
                Privilege.TakeOwnership,
                process.GetPrivilegeState(Privilege.TakeOwnership));
        }

        // Privilege is disabled outside the using block.
        Console.WriteLine(
            "{0} => {1}",
            Privilege.TakeOwnership,
            process.GetPrivilegeState(Privilege.TakeOwnership));
    }
}
```