<header class="entry-header page-header">

# Create/Open the embedded file system.

</header>

<div class="entry-content">

The access to the embedded file system provided by [DidiSoft EmbeddedFS](https://github.com/didisoft/embeddedfs) is performed via the constructors of the **EmDriveInfo** class. This article illustrates how to create or open an embedded file system.

**Table of contents**

*   *   [Create/Open in RAM memory](#ram)
    *   [Create/Open in file](#file)
    *   [Create/Open in file with password](#file2)
    *   [Check if a file password protected](#check)
    *   [Change the password of a file system](#change)
    *   [Properties of an EmDriveInfo instance](#props)

<a name="ram"></a>

### Create/Open embedded file system in the RAM memory

An embedded file system contained in the RAM memory will live until the calling application runs. If we want to persist it we can do so with the **EmDriveInfo.SaveTo** methods.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>
<span style="color: #008000;">...</span>
<span style="color: #0000FF;">EmDriveInfo</span> drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008080; font-style: italic;">// load from a previously persisted location</span>
drive<span style="color: #008000;">.</span><span style="color: #0000FF;">LoadFrom</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Data\embedded.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008080; font-style: italic;">// persist the data if needed</span>
drive<span style="color: #008000;">.</span><span style="color: #0000FF;">SaveTo</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Data\embedded.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

using EmbeddedFS; ... EmDriveInfo drive = new EmDriveInfo(); // load from a previously persisted location drive.LoadFrom(@"c:\Data\embedded.fs"); // persist the data if needed drive.SaveTo(@"c:\Data\embedded.fs");

</div>

<a name="file"></a>

### Create/Open embedded file system inside a file

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;">EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\drive2.efs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

EmDriveInfo drive = new EmDriveInfo(@"c:\Temp\drive2.efs");

</div>

<a name="file2"></a>

### Create/Open embedded file system file protected with a password

A password-protected embedded file system file is AES-256 encrypted with a key derived from the password.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;">EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\drive2.efs"</span>, <span style="color: #666666;">"my password"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

EmDriveInfo drive = new EmDriveInfo(@"c:\Temp\drive2.efs", "my password");

</div>

<a name="check"></a>

### Check if a file password protected

Here is how to check if an embedded file system file is password protected

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #6666cc; font-weight: bold;">bool</span> hasPassword <span style="color: #008000;">=</span> EmDriveInfo<span style="color: #008000;">.</span><span style="color: #0000FF;">IsPasswordProtected</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\drive2.efs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008080; font-style: italic;">// check if a password mathes the password of an embedded file system</span>
<span style="color: #6666cc; font-weight: bold;">bool</span> passwordMatches <span style="color: #008000;">=</span> EmDriveInfo<span style="color: #008000;">.</span><span style="color: #0000FF;">CheckPassword</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\drive2.efs"</span>, <span style="color: #666666;">"pass 123"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

bool hasPassword = EmDriveInfo.IsPasswordProtected(@"c:\Temp\drive2.efs"); // check if a password mathes the password of an embedded file system bool passwordMatches = EmDriveInfo.CheckPassword(@"c:\Temp\drive2.efs", "pass 123");

</div>

<a name="change"></a>

### Change the password of a file system

The password of an embedded file system file can also be changed

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #008080; font-style: italic;">// set a password for an unprotected file system</span>
EmDriveInfo<span style="color: #008000;">.</span><span style="color: #0000FF;">SetPassword</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\drivewithpass.efs"</span>, <span style="color: #666666;">"my password"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008080; font-style: italic;">// change the password of a file system already protected with a password</span>
EmDriveInfo<span style="color: #008000;">.</span><span style="color: #0000FF;">ChangePassword</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\drivewithpass.efs"</span>, <span style="color: #666666;">"old password"</span>, <span style="color: #666666;">"new password"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

// set a password for an unprotected file system EmDriveInfo.SetPassword(@"c:\Temp\drivewithpass.efs", "my password"); // change the password of a file system already protected with a password EmDriveInfo.ChangePassword(@"c:\Temp\drivewithpass.efs", "old password", "new password");

</div>

The password change methods and the EmDriveInfo constructor that opens the file system from a file will throw EmbeddedFS.Exceptions.PassworrdException when the provided opening password doesn’t match. In that case, it is a good practice to enclose our code with try/catch:

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #008080; font-style: italic;">// set a password for an unprotected file system</span>
<span style="color: #0600FF; font-weight: bold;">try</span> <span style="color: #008000;">{</span>
  <span style="color: #008080; font-style: italic;">// change the password of a file system already protected with a password</span>
  EmDriveInfo<span style="color: #008000;">.</span><span style="color: #0000FF;">ChangePassword</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\drivewithpass.efs"</span>, <span style="color: #666666;">"old password"</span>, <span style="color: #666666;">"new password"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008000;">}</span> <span style="color: #0600FF; font-weight: bold;">catch</span> <span style="color: #008000;">(</span>EmbeddedFS<span style="color: #008000;">.</span><span style="color: #0000FF;">Exceptions</span><span style="color: #008000;">.</span><span style="color: #0000FF;">PasswordException</span><span style="color: #008000;">)</span>
<span style="color: #008000;">{</span>
  Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span><span style="color: #666666;">"The provided password doesn't match"</span><span style="color: #008000;">)</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

// set a password for an unprotected file system try { // change the password of a file system already protected with a password EmDriveInfo.ChangePassword(@"c:\Temp\drivewithpass.efs", "old password", "new password"); } catch (EmbeddedFS.Exceptions.PasswordException) { Console.WriteLine("The provided password doesn't match") }

</div>

<a name="props"></a>

### Properties of an EmDriveInfo instance

An embedded file system instance contains a set of self-explanatory properties similar to those available in [System.IO.DriveInfo](https://docs.microsoft.com/en-us/dotnet/api/system.io.driveinfo). Probably the most used one is **RootDirectory**.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;">Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">AvailableFreeSpace</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">DriveFormat</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">FullName</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">InMemory</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">RootDirectory</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">TotalFreeSpace</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">TotalSize</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">VolumeLabel</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

Console.WriteLine(drive2.AvailableFreeSpace); Console.WriteLine(drive2.DriveFormat); Console.WriteLine(drive2.FullName); Console.WriteLine(drive2.InMemory); Console.WriteLine(drive2.RootDirectory); Console.WriteLine(drive2.TotalFreeSpace); Console.WriteLine(drive2.TotalSize); Console.WriteLine(drive2.VolumeLabel);

</div>

#### Root Directory

A newly created embedded file system always contains a [Root Directory](/embeddedfs/examples/folder/#path).

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;">Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">AvailableFreeSpace</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo rootDir <span style="color: #008000;">=</span> drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">RootDirectory</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

Console.WriteLine(drive2.AvailableFreeSpace); EmDirectoryInfo rootDir = drive2.RootDirectory;

</div>

### Summary

This page is a starting point for using the embedded file system API offered by EmbeddedFS.dll.

Probably from here, you can visit the chapters for working with files and [folders](https://github.com/didisoft/embeddedfs/wiki/Working-with-folders).

</div>