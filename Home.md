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
```C#
TakeOwnership => Enabled
TakeOwnership => Disabled
```

**Example 2: Using the Extension Methods**

```C#
using System;
using System.Diagnostics;
using System.Linq;
using ProcessPrivileges;

internal static class ProcessPrivilegesExample
{
    public static void Main()
    {
        // Get the current process.
        Process process = Process.GetCurrentProcess();

        // Get the privileges and associated attributes.
        PrivilegeAndAttributesCollection privileges = process.GetPrivileges();

        int maxPrivilegeLength = privileges.Max(privilege => privilege.Privilege.ToString().Length);

        foreach (PrivilegeAndAttributes privilegeAndAttributes in privileges)
        {
            // The privilege.
            Privilege privilege = privilegeAndAttributes.Privilege;

            // The privilege state.
            PrivilegeState privilegeState = privilegeAndAttributes.PrivilegeState;

            // Write out the privilege and its state.
            Console.WriteLine(
                "{0}{1} => {2}",
                privilege,
                GetPadding(privilege.ToString().Length, maxPrivilegeLength),
                privilegeState);
        }

        Console.WriteLine();

        // Privileges can only be enabled on a process if they are disabled.
        if (process.GetPrivilegeState(Privilege.TakeOwnership) == PrivilegeState.Disabled)
        {
            // Enable the TakeOwnership privilege on it.
            AdjustPrivilegeResult result = process.EnablePrivilege(Privilege.TakeOwnership);

            // Get the state of the TakeOwnership privilege.
            PrivilegeState takeOwnershipState = process.GetPrivilegeState(Privilege.TakeOwnership);

            // Write out the TakeOwnership privilege, its state and the result.
            Console.WriteLine(
                "{0}{1} => {2} ({3})",
                Privilege.TakeOwnership,
                GetPadding(Privilege.TakeOwnership.ToString().Length, maxPrivilegeLength),
                takeOwnershipState,
                result);
        }
    }

    private static string GetPadding(int length, int maxLength)
    {
        int paddingLength = maxLength - length;
        char[] padding = new char[paddingLength];
        for (int i = 0; i < paddingLength; i++)
        {
            padding[i] = ' ';
        }

        return new string(padding);
    }
}
```

```C#
ChangeNotify         => Enabled
Security             => Disabled
Backup               => Disabled
Restore              => Disabled
SystemTime           => Disabled
Shutdown             => Enabled
RemoteShutdown       => Disabled
TakeOwnership        => Disabled
Debug                => Enabled
SystemEnvironment    => Disabled
SystemProfile        => Disabled
ProfileSingleProcess => Disabled
IncreaseBasePriority => Disabled
LoadDriver           => Enabled
CreatePagefile       => Disabled
IncreaseQuota        => Enabled
Undock               => Enabled
ManageVolume         => Disabled
Impersonate          => Enabled
CreateGlobal         => Enabled

TakeOwnership        => Enabled (PrivilegeModified)
```

**Example 3: Reusing an Access Token Handle**

```C#
using System;
using System.Diagnostics;
using ProcessPrivileges;

internal static class ReusingAccessTokenHandleExample
{
    public static void Main()
    {
        // Access token handle reused within the using block.
        using (AccessTokenHandle accessTokenHandle =
            Process.GetCurrentProcess().GetAccessTokenHandle(
                TokenAccessRights.AdjustPrivileges | TokenAccessRights.Query))
        {
            // Enable privileges using the same access token handle.
            AdjustPrivilegeResult backupResult = accessTokenHandle.EnablePrivilege(Privilege.Backup);
            AdjustPrivilegeResult restoreResult = accessTokenHandle.EnablePrivilege(Privilege.Restore);

            Console.WriteLine(
                "{0} => {1} ({2})",
                Privilege.Backup,
                accessTokenHandle.GetPrivilegeState(Privilege.Backup),
                backupResult);

            Console.WriteLine(
                "{0} => {1} ({2})",
                Privilege.Restore,
                accessTokenHandle.GetPrivilegeState(Privilege.Restore),
                restoreResult);
        }
    }
}
```

```C#
Backup => Enabled (PrivilegeModified)
Restore => Enabled (PrivilegeModified)
```

**Privileges**

Privileges


Privilege  | Constant |  Enum  |  Description  |  Support Baseline
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column